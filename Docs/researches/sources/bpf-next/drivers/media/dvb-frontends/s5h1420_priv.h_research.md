# Research: sources/bpf-next/drivers/media/dvb-frontends/s5h1420_priv.h

Source group: `group-002120-0f3a1b48ea08`
Grouped report: `Docs/researches/groups/group-002120-0f3a1b48ea08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/s5h1420_priv.h`
- Purpose: private register-name enum for S5H1420.
- Important symbols/config:
  - `enum s5h1420_register` assigns symbolic names to byte addresses across PLL, QPSK, loop, FEC/Viterbi, MPEG, DiSEqC, RF, and error registers.
- Dependencies/integration:
  - Used heavily by `s5h1420.c` for readability in tuning/setup paths.
- Risks:
  - Pure register alias file; correctness depends entirely on matching silicon definitions.
- Study notes:
  - Useful as a map when following `s5h1420_set_frontend()` and post-lock tuning.
