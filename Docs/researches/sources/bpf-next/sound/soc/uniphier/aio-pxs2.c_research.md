# Research: sources/bpf-next/sound/soc/uniphier/aio-pxs2.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/uniphier/aio-pxs2.c`
- Purpose: PXs2-specific UniPhier AIO topology/capability table, analogous to `aio-ld11.c` but with a smaller endpoint set and different routing.
- Important symbols: `uniphier_aio_pxs2[]` defines line/aux/HDMI/SPDIF paths; `uniphier_aio_dai_pxs2[]` exposes corresponding DAI capabilities and binds `uniphier_aio_i2s_pxs2_ops` or `uniphier_aio_spdif_pxs2_ops*`; `uniphier_aio_pxs2_spec` is the exported chip description.
- Dependencies/integration: same common UniPhier AIO core and `aio.h` abstractions; OF `compatible = "socionext,uniphier-pxs2-aio"` selects this layout during `uniphier_aio_probe`.
- Risks: SPDIF PCM and compressed variants again share physical resources; rates are mostly fixed at 48 kHz, so board/user expectations must match these static limits.
- Study notes: compare with LD11 to see how chip support is added by declarative tables instead of per-SoC control logic.
