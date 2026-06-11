# Research: sources/bpf-next/sound/pci/au88x0/au88x0_wt.h

Source group: `group-004238-9c5d04f4cbe7`
Grouped report: `Docs/researches/groups/group-004238-9c5d04f4cbe7_research.md`

## `sources/bpf-next/sound/pci/au88x0/au88x0_wt.h`
Purpose: WT register-address macros and voice state structure.

Important symbols/configuration: bank/voice address macros (`WT_CTRL`, `WT_SRAMP`, `WT_STEREO`, `WT_PARM`, `WT_DELAY`, etc.), `NR_WT_PB=0x20`, and `wt_voice_t` cached parameter fields.

Dependencies: consumed by `au88x0_synth.c` and likely other WT code in the wider driver.

Integration role: defines the MMIO layout contract for wavetable banks and voices.

Risks: comments acknowledge incomplete understanding of parameter registers. Many addresses are computed by layering bit shifts, so off-by-one misunderstandings would be hard to debug.

Study notes: banks are 32 voices each, with a `0x8000` register boundary; that explains why some APIs accept either voice or bank indices depending on register class.
