# Research: sources/bpf-next/drivers/media/tuners/fc2580_priv.h

Source group: `group-002238-efd4c5540893`
Grouped report: `Docs/researches/groups/group-002238-efd4c5540893_research.md`

## `sources/bpf-next/drivers/media/tuners/fc2580_priv.h`
- Purpose: private FC2580 state plus initialization/tuning LUTs.
- Important symbols: `struct fc2580_dev`, init register script `fc2580_init_reg_vals[]`, PLL table `fc2580_pll_lut[]`, IF filter table, and large frequency-to-register template table `fc2580_freq_regs_lut[]`.
- Dependencies: regmap, V4L2 controls/subdev, math64.
- Integration role: data definitions driving almost all register programming in `fc2580.c`.
- Risks: `0xff` means “don’t care” only in the frequency-register table and only via the specialized writer; misuse elsewhere would be wrong.
- Study notes: this header is the real hardware tuning database; the `.c` mostly selects entries and writes them.
