# Research: sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_core.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf_core.c`
- Purpose: core setup/power-management code for the PDAudioCF PCMCIA capture device and its AK4117 S/PDIF receiver.
- Important symbols: `pdacf_ak4117_read/write()` implement serialized register access over FPGA registers; `pdacf_reset()` sequences `PDAUDIOCF_PDN`/`PDAUDIOCF_RST`; `snd_pdacf_ak4117_create()` programs AK4117 defaults and matching FPGA bits; `snd_pdacf_suspend()/resume()` manage ALSA power state and link re-lock.
- Dependencies: ALSA core/info APIs, `snd_ak4117_*` helpers, low-level `pdacf_reg_read/write()` and register/bit definitions from `pdaudiocf.h`.
- Integration role: creates `struct snd_pdacf`, exposes a proc entry, initializes AK4117 callbacks, caches suspend state in `suspend_reg_scr`, and restores FPGA registers on resume via `pdacf_reinit()`.
- Risks: AK4117 access is polling-based with fixed 1000-iteration `udelay(5)` loops; timeout paths log and bail but return `0` on read failure. Direct `inw/outw` is mixed with cached `regmap` writes, so cache/hardware divergence is an intentional concern around suspend/powerdown.
- Study notes: the LED state reflects AK4117 lock via `snd_pdacf_ak4117_change()`. Interrupt enable and transport config are restored from `chip->regmap`, so other files that mutate `IER`/`TCR` affect resume behavior.
