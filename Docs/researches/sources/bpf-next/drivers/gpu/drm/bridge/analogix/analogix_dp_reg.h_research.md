# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.h

Source group: `group-001614-27c4170704da`
Grouped report: `Docs/researches/groups/group-001614-27c4170704da_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.h`
- Purpose: offset and bitfield definitions for the MMIO Analogix DP block.
- Important symbols/configuration: register offsets for reset/interrupt/video/link/AUX/PSR blocks, training-pattern encodings, power-domain bits, AUX transaction fields, and SOC general control flags.
- Dependencies: consumed by `analogix_dp_reg.c`.
- Integration role: maps the entire MMIO programming surface for the generic DP core.
- Risks: this header mixes standard and Rockchip-specific meanings for some registers/bits; duplicated comment labels and packed bitfield macros make it easy to misuse values if callers do not follow the exact hardware sequence.
- Study notes: the AUX block around `0x780`-`0x7c0` and the link-training block around `0x680` are the key areas to read alongside `analogix_dp_transfer()` and the training code.
