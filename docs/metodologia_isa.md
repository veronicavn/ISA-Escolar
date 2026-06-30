# Sistema ISA-Escolar

## Índice de Sustentabilidade da Água em Escolas

### Metodologia Oficial do Sistema
Versão 1.0

---

# 1. Objetivo

O Sistema ISA-Escolar é uma plataforma de monitoramento e gestão do consumo de água em unidades escolares, desenvolvida para apoiar diretores, gestores e redes de ensino na avaliação da sustentabilidade hídrica das escolas.

O sistema calcula automaticamente o Índice de Sustentabilidade da Água (ISA), permitindo acompanhar a evolução do consumo, comparar escolas de uma mesma rede e subsidiar ações de planejamento e conservação dos recursos hídricos.

O índice foi desenvolvido para integrar informações de consumo de água, infraestrutura hídrica, práticas de gestão e fatores climáticos em um único indicador sintético.

---

# 2. Estrutura Geral do Índice

O ISA é composto por duas dimensões principais:

- Subíndice Operacional (IO)
- Subíndice Estrutural (IE)

Após o cálculo desses componentes, aplica-se um fator de ajuste climático, produzindo o ISA Final.

Fluxo geral:

Consumo mensal

↓

Consumo per capita corrigido

↓

Normalização

↓

Score de consumo

↓

Tendência temporal

↓

Subíndice Operacional

↓

Subíndice Estrutural

↓

Ajuste climático

↓

ISA Final

↓

Classificação

---

# 3. Consumo Per Capita Corrigido

## Objetivo

Estimar o consumo médio diário de água por usuário equivalente da escola.

## Fórmula

CP = (C × 1000) / [D × (A + αF)]

Onde:

- CP = Consumo per capita (L/pessoa/dia)
- C = Consumo mensal de água (m³)
- D = Número de dias letivos do mês
- A = Número de alunos
- F = Número de funcionários
- α = Fator de equivalência funcional

## Unidade

Litros por pessoa por dia (L/pessoa/dia).

---

## Fator de Equivalência Funcional

Os funcionários apresentam padrões de consumo distintos dos alunos.

Por essa razão, o sistema utiliza um fator de equivalência funcional (α), convertendo funcionários em população equivalente.

Valor inicial adotado:

α = 0,35

Interpretação:

Cada funcionário equivale inicialmente a 35% do consumo médio de um aluno.

Esse parâmetro permanece configurável no sistema e poderá ser recalibrado conforme novos estudos ou dados observacionais.

---

# 4. Normalização do Consumo

O consumo per capita é convertido para uma escala de 0 a 100 utilizando percentis calculados para cada rede de ensino e ano de referência.

São utilizados:

- Percentil 10 (P10)
- Percentil 90 (P90)

Regras:

Se

CP ≤ P10

Score = 100

Se

CP ≥ P90

Score = 0

Caso contrário:

Score = 100 - 100 × (CP − P10)/(P90 − P10)

Essa abordagem evita que valores extremos distorçam o índice.

---

# 5. Tendência Temporal

A evolução do consumo é estimada por regressão linear simples.

Modelo:

y = β₀ + β₁x

Onde:

- x representa o tempo (meses)
- y representa o consumo per capita

São calculados:

- coeficiente angular (β₁)
- coeficiente de determinação (R²)
- significância estatística (p-value)

O resultado é convertido para uma escala entre 0 e 100.

Critérios:

| Situação | Score |
|----------|------|
| Redução significativa | 100 |
| Redução moderada | 80 |
| Estabilidade | 60 |
| Pequeno aumento | 30 |
| Grande aumento | 0 |

---

# 6. Subíndice Operacional

O Subíndice Operacional representa o desempenho do consumo da escola.

É calculado por:

IO = 0,70 × ScoreConsumo + 0,30 × ScoreTendência

Os pesos refletem a maior importância do consumo atual, preservando a influência da evolução temporal.

---

# 7. Subíndice Estrutural

O Subíndice Estrutural avalia as condições físicas e gerenciais da escola.

É composto por três dimensões.

## Cisterna

Peso: 30%

São avaliados:

- existência
- capacidade
- funcionamento

---

## Reúso de água

Peso: 30%

São avaliados:

- existência
- tipo
- finalidade

---

## Gestão da Água

Peso: 40%

São considerados:

- plano de gestão da água
- hidrômetros setorizados
- manutenção periódica
- auditoria recente

---

## Fórmula

IE = 0,30C + 0,30R + 0,40G

Onde:

- C = Score da cisterna
- R = Score do reúso
- G = Score de gestão

Todos os componentes são normalizados entre 0 e 100.

---

# 8. Fator Climático

O objetivo do fator climático é considerar diferenças regionais de disponibilidade hídrica sem provocar distorções no índice.

O fator é calculado pela normalização da precipitação anual.

IA = (P − Pmin)/(Pmax − Pmin)

Onde:

- P = precipitação anual da escola
- Pmin = menor precipitação observada na rede
- Pmax = maior precipitação observada na rede

O valor obtido varia entre 0 e 1.

O ajuste climático é realizado por:

ISAajustado = ISA × (0,85 + 0,30 × IA)

Essa abordagem evita saturação observada em métodos baseados apenas na razão entre precipitações.

---

# 9. Índice Final

O ISA bruto é calculado por:

ISA = 0,60 × IO + 0,40 × IE

Após o ajuste climático:

ISAFinal = ISA × (0,85 + 0,30 × IA)

O resultado final permanece limitado ao intervalo entre 0 e 100.

---

# 10. Intervalo de Confiança

O sistema estima a incerteza do índice utilizando métodos estatísticos.

Sempre que possível, o intervalo de confiança será obtido por bootstrap ou pelo erro padrão das estimativas.

IC = ISA ± 1,96 × EP

Onde:

EP representa o erro padrão da estimativa.

Essa abordagem substitui o intervalo fixo (±5), permitindo representar a variabilidade real dos dados.

---

# 11. Classificação do ISA

| ISA | Classificação |
|------|--------------|
| ≥ 80 | Excelente |
| 60 a 79,99 | Sustentável |
| 40 a 59,99 | Moderado |
| 20 a 39,99 | Vulnerável |
| < 20 | Crítico |

---

# 12. Dados Armazenados

Para cada medição mensal são registrados:

- consumo mensal;
- consumo per capita;
- score de consumo;
- score de tendência;
- subíndice operacional;
- subíndice estrutural;
- fator climático;
- ISA bruto;
- ISA final;
- intervalo de confiança;
- classificação;
- data e hora do processamento.

Todos os cálculos permanecem armazenados para auditoria e reprodutibilidade.

---

# 13. Princípios de Implementação

O sistema foi desenvolvido considerando os seguintes princípios:

- rastreabilidade dos cálculos;
- reprodutibilidade científica;
- transparência metodológica;
- escalabilidade;
- interoperabilidade com PostgreSQL/PostGIS;
- integração com sistemas estatísticos (R e Python);
- possibilidade de atualização futura da metodologia sem necessidade de alteração da estrutura do banco de dados.

---

# 14. Considerações Finais

O ISA-Escolar constitui um indicador composto de sustentabilidade hídrica voltado às unidades escolares.

Sua estrutura permite avaliar simultaneamente o desempenho operacional, a infraestrutura disponível, as práticas de gestão e as condições climáticas locais, oferecendo um instrumento robusto para o monitoramento da eficiência no uso da água e para o apoio à tomada de decisão em diferentes escalas administrativas.
