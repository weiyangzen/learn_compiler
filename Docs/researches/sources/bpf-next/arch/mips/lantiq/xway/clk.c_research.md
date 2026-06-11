# Research: sources/bpf-next/arch/mips/lantiq/xway/clk.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/clk.c`
Purpose: XWAY-family clock-rate derivation from CGU registers.

Important symbols/configuration: helpers `ltq_danube_*`, `ltq_ar9_*`, `ltq_vr9_*`, `ltq_ar10_*`, `ltq_grx390_*`; `DDR_HZ` derived from `ram_clocks[]` and `CGU_SYS`; SoC-specific switch/case decoding translates register fields into fixed frequency constants.

Dependencies/integration: used by XWAY `sysctrl.c` to populate static CPU/FPI/PPE clocks.

Risks: frequency decoding is entirely table/bitfield based with little validation; unknown encodings often fall back to `0` or a default clock.

Study notes: this file is pure frequency policy; it does not program clocks.
