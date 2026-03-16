# Workshop DevOps na Nuvem - GitOps com Argo CD

Este repositório contém os manifests Kubernetes criados durante o workshop **DevOps na Nuvem**, com foco em prática de **GitOps usando Argo CD**.

## Visão Geral

A aplicação é composta por dois serviços:

- `frontend` (Deployment + Service NodePort `30001`)
- `backend` (Deployment + Service NodePort `30000`)

Os recursos são organizados com **Kustomize** no arquivo `kustomization.yml`, incluindo versionamento de imagens por `newTag`.

## GitOps com Argo CD

O Argo CD monitora este repositório e sincroniza automaticamente o estado do cluster com o estado declarado em Git:

- `argocd/application.yml` define a `Application`
- `syncPolicy.automated.selfHeal: true` mantém autocorreção de drift
- `path: .` aplica os manifests a partir da raiz do repositório

## Screenshot

Painel do Argo CD mostrando a aplicação sincronizada com o repositório:

![Painel do Argo CD](screenshots/argocd-panel.png)

## Estrutura

- `argocd/application.yml`: configuração da aplicação no Argo CD
- `backend/deploy.yml`: deployment do backend
- `backend/service.yml`: service do backend
- `frontend/deploy.yml`: deployment do frontend
- `frontend/service.yml`: service do frontend
- `kustomization.yml`: composição dos recursos e tags de imagem

## Como aplicar

1. Aplique a aplicação do Argo CD:

```bash
kubectl apply -f argocd/application.yml
```

2. Após sincronização, valide os recursos:

```bash
kubectl get deploy,svc -n default
```

---

Projeto de estudo para demonstrar fluxo GitOps com Kubernetes, Kustomize e Argo CD.
