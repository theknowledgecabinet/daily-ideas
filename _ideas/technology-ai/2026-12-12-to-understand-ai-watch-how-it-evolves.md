---
layout: idea
title: To Understand AI, Watch How It Evolves
date: 2026-12-12 08:13:46 +0000
description: 'The same reflex reaches outside AI: the history of how something got here often explains its present shape better than any snapshot of that shape does.'
permalink: /technology-ai/2026-12-12-to-understand-ai-watch-how-it-evolves/
kind: article
kind_label: Article
icon: 📰
topic: Technology & AI
topic_slug: technology-ai
colour: '#2b6cb0'
source: Quanta Magazine
source_url: https://www.quantamagazine.org/to-understand-ai-watch-how-it-evolves-20250924/
author: Ben Brubaker
published: '2025-09-24'
takeaways:
- The process that made something is often the key to what it is; a snapshot of the finished thing can mislead.
- 'What looks essential in a trained system may be vestigial: in one case, blocking the ''cat neurons'' during training made the model better, not worse.'
- To test whether a feature is truly causal, perturb it and see if behaviour changes, or compare many independently produced examples.
caveats: This is one researcher's programme, not settled consensus. Much of the evidence comes from smaller, open models and image classifiers; it is not yet clear that the same training-history reasoning explains the very large proprietary models, and companies rarely share the intermediate checkpoints the argument depends on.
try_this: Next time you explain why a habit, a workplace, or a piece of software behaves the way it does, spend ten minutes asking how it got there before describing its current shape. The origin usually explains more than the snapshot.
why: 'The same reflex reaches outside AI: the history of how something got here often explains its present shape better than any snapshot of that shape does.'
audio:
  url: /assets/ideas/2026-12-12-to-understand-ai-watch-how-it-evolves/audio.mp3
  bytes: 1140428
  seconds: 190
  length: 3 min
image:
  card:
    url: /assets/ideas/2026-12-12-to-understand-ai-watch-how-it-evolves/card.webp
    w: 400
    h: 531
  medium:
    url: /assets/ideas/2026-12-12-to-understand-ai-watch-how-it-evolves/medium.webp
    w: 800
    h: 1061
  large:
    url: /assets/ideas/2026-12-12-to-understand-ai-watch-how-it-evolves/large.webp
    w: 1029
    h: 1365
  share:
    url: /assets/ideas/2026-12-12-to-understand-ai-watch-how-it-evolves/share.jpg
  color: '#b0b0b0'
  alt: Dobzhansky no Brasil em 1943
  artist: Unknown author Unknown author
  licence: Public domain
  licence_url: null
  page: https://commons.wikimedia.org/wiki/File:Dobzhansky_no_Brasil_em_1943.jpg
prev:
  url: /philosophy/2026-12-11-one-must-imagine-sisyphus-happy/
  title: One must imagine Sisyphus happy
---
{% raw %}
Most attempts to understand a language model examine the finished product. You open a trained network and try to map what is happening inside it. Naomi Saphra, who works at Harvard's Kempner Institute, thinks that is the wrong place to start. The more interesting questions are about the training process itself, the long sequence of tiny adjustments by which the network learns to predict the next word. She borrows a line from the evolutionary biologist Theodosius Dobzhansky, who claimed that nothing in biology makes sense except in the light of evolution, and turns it around: nothing in AI makes sense except in the light of stochastic gradient descent, the algorithm that drives the training.

The reason this matters is that a finished model can mislead you. Open up a trained network and you may find structures that look obviously important, a neuron, say, that fires right before the model is about to produce French. You can even confirm the link by nudging the neuron's activity and watching the French output shift. But that shows only how the model behaves now; it says nothing about why the model ended up this way. Some of what you find may be vestigial, formed early in training and no longer doing useful work, or even holding the model back. You would need to know the history to tell.

Saphra illustrates the trap with a concrete case. In networks trained to classify images, individual neurons sometimes light up very strongly for a single class, pictures of cats, for instance. The obvious reading is that the model needs those neurons. Yet researchers found that if you intervene during training to stop such highly selective neurons forming, performance actually goes up. They were not load-bearing. Her method for telling real cause from coincidence is to lean on random variation: run the training several times from different random starting points, then look for structures whose formation lines up across runs with shifts in behaviour. If the same structure keeps appearing together with the same capability across many independent starts, the connection is hard to dismiss.
{% endraw %}
