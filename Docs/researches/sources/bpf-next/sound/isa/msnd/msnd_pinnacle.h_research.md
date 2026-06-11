# Research: sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/msnd/msnd_pinnacle.h`
- Purpose: Pinnacle/Fiji-specific register, config-port, DSP message, SRAM queue, and SMA layout definitions.
- Important configuration: config-register indices (`IREG_*`), logical-device activation fields, DSP reset/block-select registers, Pinnacle DSPQ size/buffer location, and large SMA map including per-source pots, mixer levels, DAT fields, and play/record rate fields.
- Integration role: drives the Pinnacle code paths in probe/config/reset/mixer logic and supplies firmware names `pndspini.bin` / `pndsperm.bin`.
- Dependencies: consumed alongside common definitions in [`msnd.h`](#/home/sansha/Github/learn_compiler/sources/bpf-next/sound/isa/msnd/msnd.h).
- Risks: this header encodes both PnP/config-port programming ABI and shared-memory ABI; errors here would break device bring-up or mixer/DSP coordination silently.
- Study notes: the large SMA block explains why `snd_msnd_init_sma()` and mixer setup differ between Pinnacle and Classic.
