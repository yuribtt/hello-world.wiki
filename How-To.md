# How To

## Estrutura de Dados

O modelo de grafo é representado por 3 classes no Graphast: 

NodeImpl

EdgeImpl
> Observe que *EdgeImpl* não referência os objetos nós que a formam, mas sim os **id** dos *NodeImpl*

GraphImpl
> Observe que *GraphImpl* não referência os objetos nós e arestas que o formam, mas sim os **id** dos *NodeImpl* e das *EdgeImpl*

