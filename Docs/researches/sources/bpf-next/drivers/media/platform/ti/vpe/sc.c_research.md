# Research: sources/bpf-next/drivers/media/platform/ti/vpe/sc.c

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/sc.c`
Purpose: TI scaler helper library for selecting polyphase coefficient tables, programming scaler shadow registers, and mapping the scaler MMIO resource.

Important symbols/configuration: `sc_set_hs_coeffs()` chooses a horizontal coefficient bank based on effective post-decimation width ratio; `sc_set_vs_coeffs()` does the same for vertical scaling. `sc_config_scaler()` computes decimation, linear accumulator increments, optional RAV mode for strong vertical downscale, and populates multiple register groups (`sc_reg0`, `sc_reg8`, `sc_reg17`) plus derived offsets to specific shadow registers.

Dependencies: MMIO/platform APIs, register macros from `sc.h`, and large coefficient tables from `sc_coeff.h`.

Integration role: reusable math/packing layer for the TI scaler block. Like CSC, it fills caller-owned shadow register arrays rather than directly writing the live hardware block, which fits DMA-fed configuration pipelines.

Risks: ratio handling mixes fixed-point arithmetic, decimation, and special RAV mode; off-by-one errors would directly affect scaling correctness. `sc_config_scaler()` bypasses scaling when sizes match, but otherwise assumes linear scaling only. Register pointer arithmetic (`sc_reg9 = sc_reg8 + 1`, etc.) depends on the caller supplying correctly laid-out shadow memory.

Study notes: understand the decimation/RAV decision tree first, then the coefficient loaders. The helper is compact, but the arithmetic is hardware-specific.
