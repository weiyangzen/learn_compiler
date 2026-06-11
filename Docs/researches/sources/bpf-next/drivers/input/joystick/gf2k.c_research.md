# Research: sources/bpf-next/drivers/input/joystick/gf2k.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/gf2k.c`
- Purpose: Genius Flight 2000 family gameport driver that switches devices into digital mode and decodes packed triplet-based reports.
- Important symbols/config: device tables (`gf2k_names`, `gf2k_axes`, `gf2k_hats`, `gf2k_joys`, `gf2k_pads`, `gf2k_lens`); trigger sequences `gf2k_seq_reset` and `gf2k_seq_digital`; `gf2k_get_bits()`/`GB()` extract fields from captured triplets.
- Dependencies/integration: raw gameport, polling, input device with axis/button capabilities inferred from decoded device ID.
- Risks/study notes: `#ifdef RESET_WORKS` is disabled and code forcibly assigns `gf2k->id = 6`, which is a visible correctness risk; protocol detection and init are timing-heavy; calibration uses a first live sample to derive axis ranges.
