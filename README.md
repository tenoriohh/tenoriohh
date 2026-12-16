<!-- ═══════════════════════════════════════════════════════════════
     README.md · rev 2.0
     Troque SEU_USUARIO, SEU NOME, links e textos pelos seus.
     ═══════════════════════════════════════════════════════════════ -->

<div align="center">

<img src="./assets/header.svg" width="100%" alt="Placa de circuito animada com o meu nome no microcontrolador"/>

<a href="https://github.com/SEU_USUARIO">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=2800&pause=900&color=E0E0E0&center=true&vCenter=true&width=720&lines=%3E+inicializando+firmware...+%5B+OK+%5D;Hardware+Designer+%2F%2F+Embedded+Developer;do+esquem%C3%A1tico+ao+bring-up%2C+do+registrador+ao+produto;while(1)+%7B+projetar()%3B+soldar()%3B+depurar()%3B+%7D" alt="Texto digitando"/>
</a>

<br/>

<a href="https://www.linkedin.com/in/SEU_LINKEDIN"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:SEU@EMAIL.COM"><img src="https://img.shields.io/badge/Email-1a1a1a?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://SEU_SITE.com"><img src="https://img.shields.io/badge/Portfolio-333333?style=for-the-badge&logo=About.me&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=SEU_USUARIO&style=for-the-badge&color=555555&label=VISITAS" alt="visitas"/>

</div>

<br/>

```console
U-Boot 2026.12 (SEU_USUARIO-board)

CPU:   Cérebro humano @ café-MHz
DRAM:  muitas ideias, pouco tempo
Loading kernel ............................. done
[    0.000000] Booting perfil...
[    0.004211] i2c-0: dispositivo encontrado em 0x48 -> "SEU NOME"
[    0.008764] spi-1: carregando habilidades .............. [ OK ]
[    0.012003] gpio: LED_STATUS = ON
[    0.016512] uart0: 115200 8N1 — pronto pra conversar

SEU_USUARIO login: visitante
visitante@github:~$ whoami
```

```c
/* engineer.h — definição de mim mesmo */
typedef struct {
    const char *nome;          // "SEU NOME"
    const char *base;          // "Brasil 🇧🇷"
    const char *cargo[2];      // { "Hardware Designer", "Embedded Developer" }
    const char *foco_atual;    // "PCBs de 4+ camadas, RTOS e IoT de baixo consumo"
    const char *aprendendo;    // "Rust embarcado e Zephyr"
    uint8_t     xicaras_cafe;  // 0xFF  (overflow frequente)
    bool        fumaca_magica; // false  (na maioria das vezes)
} engineer_t;

const engineer_t eu = {
    .nome        = "SEU NOME",
    .base        = "Brasil",
    .cargo       = { "Hardware Designer", "Embedded Developer" },
    .foco_atual  = "PCBs de 4+ camadas, RTOS e IoT de baixo consumo",
    .aprendendo  = "Rust embarcado e Zephyr",
    .xicaras_cafe = 0xFF,
    .fumaca_magica = false,
};
```

<div align="center">
<img src="./assets/scope.svg" width="100%" alt="Osciloscópio animado com sinal PWM e senoide"/>
</div>

## `> SELECT MODE_`

> Clique em uma opção pra expandir. Isso é o mais perto de um menu de bootloader que o GitHub deixa a gente fazer.

<details>
<summary><b><code>[1]</code> ⚡ HARDWARE DESIGN</b> — esquemáticos, layout e bring-up</summary>
<br/>

| Etapa | O que eu faço |
|:--|:--|
| **Esquemático** | Arquitetura de alimentação, seleção de componentes, proteção ESD, análise de tolerâncias |
| **Layout** | PCBs multicamadas, roteamento de pares diferenciais, controle de impedância, DFM/DFA |
| **Sinais** | Integridade de sinal e de alimentação, desacoplamento, EMI/EMC |
| **Bring-up** | Primeira energização, medição de rails, debug com osciloscópio e analisador lógico |

<p>
<img src="https://img.shields.io/badge/KiCad-000000?style=flat-square&logo=kicad&logoColor=white"/>
<img src="https://img.shields.io/badge/Altium-1a1a1a?style=flat-square&logo=altiumdesigner&logoColor=white"/>
<img src="https://img.shields.io/badge/LTspice-333333?style=flat-square&logoColor=white"/>
<img src="https://img.shields.io/badge/FreeCAD-000000?style=flat-square&logo=freecad&logoColor=white"/>
<img src="https://img.shields.io/badge/Fusion_360-1a1a1a?style=flat-square&logo=autodesk&logoColor=white"/>
</p>
</details>

<details>
<summary><b><code>[2]</code> 🧠 FIRMWARE & EMBARCADOS</b> — do registrador ao RTOS</summary>
<br/>

| Camada | Stack |
|:--|:--|
| **Bare-metal** | C, C++, registradores, interrupções, DMA, linker scripts |
| **RTOS** | FreeRTOS, Zephyr, tarefas, filas, semáforos |
| **Protocolos** | UART, I²C, SPI, CAN, USB, Modbus, BLE, Wi-Fi, MQTT |
| **Linux embarcado** | Yocto, Buildroot, device tree, drivers |
| **Debug** | JTAG/SWD, GDB, OpenOCD, Segger J-Link |

<p>
<img src="https://img.shields.io/badge/C-000000?style=flat-square&logo=c&logoColor=white"/>
<img src="https://img.shields.io/badge/C++-1a1a1a?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/Rust-333333?style=flat-square&logo=rust&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-000000?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/STM32-1a1a1a?style=flat-square&logo=stmicroelectronics&logoColor=white"/>
<img src="https://img.shields.io/badge/ESP32-333333?style=flat-square&logo=espressif&logoColor=white"/>
<img src="https://img.shields.io/badge/Raspberry_Pi-000000?style=flat-square&logo=raspberrypi&logoColor=white"/>
<img src="https://img.shields.io/badge/Arduino-1a1a1a?style=flat-square&logo=arduino&logoColor=white"/>
<img src="https://img.shields.io/badge/FreeRTOS-333333?style=flat-square&logoColor=white"/>
<img src="https://img.shields.io/badge/Zephyr-000000?style=flat-square&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-1a1a1a?style=flat-square&logo=linux&logoColor=white"/>
</p>
</details>

<details>
<summary><b><code>[3]</code> 🛠️ PROJETOS EM DESTAQUE</b> — o que já saiu da bancada</summary>
<br/>

| # | Projeto | Descrição | Stack |
|:-:|:--|:--|:--|
| `0x01` | [**nome-do-projeto**](https://github.com/SEU_USUARIO/projeto-1) | Placa de aquisição de dados com ADC de 24 bits | `KiCad` `STM32` `C` |
| `0x02` | [**nome-do-projeto**](https://github.com/SEU_USUARIO/projeto-2) | Nó IoT de ultra baixo consumo, anos com uma bateria | `ESP32` `Zephyr` `MQTT` |
| `0x03` | [**nome-do-projeto**](https://github.com/SEU_USUARIO/projeto-3) | Controlador de motor BLDC com FOC | `Altium` `FreeRTOS` `CAN` |
| `0x04` | [**nome-do-projeto**](https://github.com/SEU_USUARIO/projeto-4) | Driver Linux para sensor customizado | `Yocto` `Device Tree` `C` |

</details>

<details>
<summary><b><code>[4]</code> 📟 MAPA DE REGISTRADORES</b> — minhas habilidades em hexadecimal</summary>
<br/>

```text
 ADDR    REGISTRADOR       7   6   5   4   3   2   1   0    NÍVEL
 ─────── ───────────────── ─────────────────────────────── ──────────
 0x00    PCB_LAYOUT        ■   ■   ■   ■   ■   ■   ■   □    0xFE
 0x01    SCHEMATIC         ■   ■   ■   ■   ■   ■   ■   ■    0xFF
 0x02    C_FIRMWARE        ■   ■   ■   ■   ■   ■   ■   □    0xFE
 0x03    RTOS              ■   ■   ■   ■   ■   ■   □   □    0xFC
 0x04    SIGNAL_INTEG      ■   ■   ■   ■   ■   □   □   □    0xF8
 0x05    EMBEDDED_LINUX    ■   ■   ■   ■   □   □   □   □    0xF0
 0x06    RUST_EMBEDDED     ■   ■   ■   □   □   □   □   □    0xE0   ← carregando
 0x07    SOLDA_0402        ■   ■   ■   ■   ■   ■   ■   ■    0xFF   (mão firme)
 0x08    PACIENCIA_DEBUG   ■   ■   ■   ■   ■   ■   ■   ■    0xFF   (RO)
```

</details>

<details>
<summary><b><code>[5]</code> 📜 DATASHEET</b> — características elétricas deste engenheiro</summary>
<br/>

**Limites absolutos máximos**

| Parâmetro | Mín | Típ | Máx | Unidade |
|:--|:-:|:-:|:-:|:-:|
| Café consumido | 2 | 4 | ∞ | xícaras/dia |
| Abas de datasheet abertas | 5 | 23 | 147 | abas |
| Tempo até achar o bug | 5 | 120 | "era a solda fria" | min |
| Tensão de operação | — | 3,3 | 5,0 | V |
| Temperatura de operação | 18 | 22 | 30 | °C (ar-condicionado obrigatório) |

> ⚠️ Operar fora destes limites pode causar falha permanente do engenheiro.

</details>

<details>
<summary><b><code>[6]</code> 📡 CONTATO</b> — abrir canal UART</summary>
<br/>

```console
visitante@github:~$ screen /dev/ttySEU_NOME 115200
Conectado. Pode mandar:

  ✉  SEU@EMAIL.COM
  in linkedin.com/in/SEU_LINKEDIN
  🌐 SEU_SITE.com

Aberto a: projetos de hardware, consultoria em firmware, colaborações open hardware.
```

</details>

## `> PIPELINE.run()`

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#111111','primaryTextColor':'#f5f5f5','primaryBorderColor':'#8c8c8c','lineColor':'#8c8c8c','fontFamily':'monospace'}}}%%
flowchart LR
    A([💡 Ideia]) --> B[📐 Esquemático]
    B --> C[🧩 Layout PCB]
    C --> D[🏭 Fabricação]
    D --> E[🔥 Bring-up]
    E --> F[🧠 Firmware]
    F --> G{✅ Passou<br/>nos testes?}
    G -- sim --> H([🚀 Produto])
    G -- não --> I[🔍 Osciloscópio]
    I --> B
```

<div align="center">
<img src="./assets/logic.svg" width="100%" alt="Analisador lógico animado decodificando SPI"/>
</div>

## `> cat /sys/github/stats`

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=SEU_USUARIO&show_icons=true&include_all_commits=true&count_private=true&bg_color=0a0a0a&title_color=ffffff&text_color=a3a3a3&icon_color=ffffff&border_color=2b2b2b&ring_color=ffffff&locale=pt-br" alt="Estatísticas"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SEU_USUARIO&layout=compact&langs_count=8&bg_color=0a0a0a&title_color=ffffff&text_color=a3a3a3&border_color=2b2b2b&locale=pt-br" alt="Linguagens"/>

<img src="https://streak-stats.demolab.com?user=SEU_USUARIO&background=0A0A0A&border=2B2B2B&stroke=2B2B2B&ring=FFFFFF&fire=FFFFFF&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=A3A3A3&sideLabels=A3A3A3&dates=6B6B6B&locale=pt_BR" alt="Sequência de contribuições"/>

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=SEU_USUARIO&bg_color=0a0a0a&color=a3a3a3&line=ffffff&point=ffffff&area=true&area_color=2b2b2b&hide_border=true&custom_title=Atividade%20no%20barramento" alt="Gráfico de atividade"/>

</div>

<br/>

<details>
<summary><sub>⚠️ <b>ALTA TENSÃO — NÃO CLIQUE</b> ⚠️</sub></summary>
<br/>

```text
        ⚡ ⚡ ⚡
     .-~~~~~~~-.
    (  fumaça   )      Parabéns, você liberou a fumaça mágica.
     '-.mágica.-'      Todo eletrônico funciona à base dela:
         ) (           quando ela sai, o circuito para.
        (   )
     ┌───────────┐     Lição nº 1 do hardware:
     │  ▓▓ U1 ▓▓ │       sempre confira a polaridade
     └┬─┬─┬─┬─┬─┬┘       antes de ligar a fonte.
```

`[ RESET ]` → pressione F5 pra reiniciar o sistema.

</details>

<div align="center">

```text
─────────────────────────── EOF · 0x00 ───────────────────────────
```

<sub>Feito com solda, café e <code>volatile</code>. © SEU NOME</sub>

</div>
