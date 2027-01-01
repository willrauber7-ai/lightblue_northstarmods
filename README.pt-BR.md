# Frontier Defense Experimental — tradução PT-BR

[Original em inglês](README.md) · [Projeto de LightBlueCube](https://github.com/LightBlueCube/NorthstarMods) · [Trabalho original de Zanieon](https://github.com/Zanieon/NorthstarMods/pull/12)

Esta branch amplia o Frontier Defense, restaurando conteúdo cortado sem deixar de respeitar as configurações padrão do jogo original.

## Diferenças em relação à branch gamemode_fd

- Droz e Davis falam muito mais, incluindo diálogos nunca utilizados no jogo original.
- As malhas de navegação de vários mapas foram reconstruídas para reduzir inimigos parados.
- Evento de transporte aéreo de soldados (Grunt Dropship).
- Evento de bloqueio do Titanfall (conteúdo cortado).
- Variantes de Titãs de Elite (conteúdo cortado).
- Titãs inimigos comuns se movem mais lentamente, como no original (exceto Ronins, Mortars e Elites).
- Titãs inimigos não atacam a Colheitadeira corpo a corpo.
- Titãs nucleares não atacam corpo a corpo e surgem sempre com escudos, independentemente da dificuldade.
- Titãs Arc podem usar o Arc Cannon em vez da Leadwall, aproximando-se do Titanfall 1.
- A Colheitadeira possui filtros de dano adequados: determinados inimigos causam mais dano, como no jogo original.
- Mapas originais usam ondas baseadas em seus pontos de surgimento; os demais têm ondas personalizadas.
- Entre ondas, jogadores que morreram e novos jogadores chegam em cápsulas de desembarque em vez do transporte aéreo.
- Reapers lançam Ticks; embora ainda não saltem para telhados, continuam sendo uma ameaça.
- A seleção de Titã aparece apenas no início e permanece disponível durante a primeira onda. Após isso, fica bloqueada, inclusive se a onda for reiniciada.
- Corrigido o contorno de Autotitãs visível através de paredes.
- Corrigidos o contorno amarelo e o som de reparo das torretas desativadas.
- Corrigido o medidor de Titã não preencher instantaneamente ao reiniciar uma onda.
- Corrigida a incapacidade de soldados usarem armas antititã.
- Proteção contra bloqueio da partida: elimina soldados e Stalkers presos na geometria.
- As dicas do tutorial aparecem apenas uma vez por partida.
- Alguns mapas Live Fire são jogáveis e têm diferenças mecânicas.

## Eventos Titanfall Block e Elite Titans

**Titanfall Block:** Davis informa, no meio de uma onda, que não pode mais lançar Titãs. Até o fim da onda, ninguém acumula medidor; quem já o tinha cheio fica com 0%. Quem estiver com um Titã mantém-no, mas perdê-lo é permanente durante o evento. Pilotos sem Titã devem ajudar os outros roubando baterias dos inimigos.

**Elite Titans:** variantes fortalecidas dos Titãs normais, pilotadas por soldados. Usam modelos Prime, têm muita vida e escudo independentemente da dificuldade, movem-se sem a penalidade de velocidade dos Titãs comuns, têm maior precisão, utilizam seus núcleos, executam jogadores e usam fumaça elétrica contra rodeos. Deixam baterias em Easy e Regular, ou baterias amplificadas em Hard, Master e Insane, como os Titãs da campanha.

**Atenção:** a mecânica ENF (Execution Next Frame) executa imediatamente um Titã condenado por um ataque corpo a corpo de um Titã de Elite no primeiro frame em que o jogo registra esse estado. Respeita Stealth Auto-Eject e Phase Reflex de Ronin.

## Frontier Defense Live Fire

Configure o modo e a playlist como `fd_livefire`.

- Meadow, Deck, Township e UMA são jogáveis.
- Jogabilidade somente de pilotos.
- Três ondas com muitos inimigos surgindo continuamente, principalmente infantaria.
- Equipamentos podem ser alterados em caixas de loadout durante a onda.
- Droz e Davis protegem a Colheitadeira pessoalmente.
- O bônus em dinheiro por onda é dobrado.
- Os jogadores podem ter três torretas em vez de duas.
- A granada é obrigatoriamente a Gravity Star.
- Munição antititã é limitada; pode ser reabastecida nas caixas de loadout.
- Soldados sempre possuem um capitão com escudo no esquadrão e armas antititã.
- Stalkers sempre surgem com EPG, independentemente da dificuldade.
- Existe um único Titã público, chamado Helper Titan. O piloto que se aproxima assume sua posse; ao se afastar, perde-a.

## Novas variáveis de console

Configuração em `autoexec_ns_server`; os identificadores devem permanecer em inglês exatamente como abaixo:

- `ns_fd_grunt_primary_weapon`: lista de armas disponíveis para soldados, sorteadas no surgimento.
- `ns_fd_spectre_primary_weapon`: lista de armas disponíveis para Spectres, sorteadas no surgimento.
- `ns_fd_infantry_at_weapons`: armas antititã que soldados e Spectres tentam usar em Master ou Insane.
- `ns_fd_grunt_grenade`: define o tipo de granada que soldados usam.
- `ns_fd_disable_respawn_dropship`: padrão 0; 1 faz jogadores ressurgirem por cápsula ou diretamente no chão perto da Colheitadeira ou Loja.
- `ns_fd_min_numplayers_to_start`: padrão 1; mínimo de jogadores para iniciar as ondas.
- `ns_reaper_warpfall_kill`: padrão 1; 0 impede Reapers de matar Titãs ao surgirem por Warpfall.
- `ns_ronin_fair_phase`: padrão 0; 1 impede Ronin de morrer ao materializar-se dentro de um Titã inimigo após Phase Shift, causando 5000 de dano ao alvo.

## Novas variáveis de playlist

Use em `setplaylistvaroverrides` (todas têm valor padrão 0):

- `fd_allow_elite_titans`: 1 permite o surgimento de Titãs de Elite.
- `fd_allow_titanfall_block`: 1 permite o evento Titanfall Block em alguns mapas.
- `fd_arc_titans_uses_arc_cannon`: 1 equipa os Titãs Arc com Arc Cannon em vez de Leadwall.
- `fd_campaign_shield_captains`: 1 permite capitães com escudo da campanha nas dificuldades Master ou Insane.
- `fd_campaign_ticks`: 1 usa o modelo de Ticks da campanha nos surgimentos por cápsula, indicando que contam para concluir a onda.
- `fd_grunts_uses_grenades`: 1 permite que soldados lancem granadas.
- `fd_visible_drop_points`: 1 exibe marcadores do Titanfall para surgimento de inimigos.
- `fd_smart_pistol_easy_mode`: 1 equipa a Smart Pistol como arma secundária na dificuldade Easy.
- `fd_rodeo_highlight`: 1 colore de verde o destaque de pilotos fazendo rodeo em qualquer Titã.
- `fd_minimap_ping_sound`: 1 reproduz um sinal sonoro sutil no minimapa quando detecta o surgimento de um inimigo.
- `fd_dropship_battery_drop`: 1 faz transportes aéreos IMC destruídos deixarem uma bateria amplificada.
- `enable_rocket_turrets`: 1 substitui torretas sentinelas por torretas de foguetes não utilizadas.

## Dicas para administradores de servidores

- `fd_grunt_at_weapon_users`: de 1 a 4 soldados por esquadrão de cápsula podem usar armas antititã fora de Master e Insane; 4 significa todos.
- `fd_grunt_shield_captains`: mesmas regras para capitães com escudo.
- `fd_wave_buy_time`: duração do intervalo entre ondas, padrão 60 segundos.
- `rodeo_battery_disembark_to_pickup`: 0 permite recolher baterias passando sobre elas com um Titã, como na campanha.
- `enable_spectre_hacking`: 1 permite hackear Spectres como no Titanfall 1.

## Créditos

Documentação e implementação originais: contribuidores do R2Northstar, Zanieon e LightBlueCube, com demais autores preservados no histórico Git. Tradução PT-BR preparada para Major / willrauber7-ai. A licença MIT original e os avisos de copyright permanecem inalterados.
