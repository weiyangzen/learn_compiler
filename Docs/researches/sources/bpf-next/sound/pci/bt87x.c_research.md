# Research: sources/bpf-next/sound/pci/bt87x.c

Source group: `group-004239-450d2e2ba9b1`
Grouped report: `Docs/researches/groups/group-004239-450d2e2ba9b1_research.md`

## `sources/bpf-next/sound/pci/bt87x.c`
- Purpose: ALSA capture driver for Brooktree Bt878/Bt879 audio blocks, supporting analog or digital input depending on board model.
- Important symbols/configuration: MMIO register offsets `REG_*`; interrupt bits `INT_*`; FIFO/control bits `CTL_*`; RISC DMA instruction encoding `RISC_*`; board metadata `struct snd_bt87x_board`; runtime state `struct snd_bt87x`; module params `digital_rate` and `load_all`; allowlist `snd_bt87x_ids` and `denylist`.
- Dependencies/integration: uses ALSA PCM/control APIs plus PCI/MMIO/DMA; builds a scatter-gather RISC program in `snd_bt87x_create_risc()`; `snd_bt87x_create()` maps BAR0 and installs IRQ; probe chooses board config, creates one or two capture PCMs, and optional analog mixer controls.
- Risks: unknown boards default to guessed digital rate/config; the driver only allows one opened stream (`opened` bit); pointer reporting is interrupt-derived (`current_line`) rather than a direct hardware byte counter; parity-error handling may disable some interrupt sources after repeated observations.
- Study notes: the core logic is the board-detection path, `snd_bt87x_create_risc()`, analog vs digital hardware setup, and the interrupt path that reconciles expected versus reported RISC block progress.
