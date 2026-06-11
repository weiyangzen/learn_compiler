# Research: sources/bpf-next/sound/soc/fsl/imx-audmux.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-audmux.c`
- Purpose: low-level i.MX AUDMUX driver that exposes port configuration helpers, optional debugfs register views, DT default programming, and suspend/resume register save/restore.
- Important symbols: global `audmux_clk`, `audmux_base`, `regcache`, exported `imx_audmux_v1_configure_port()` / `imx_audmux_v2_configure_port()`, `imx_audmux_parse_dt_defaults()`, and `imx_audmux_pm`.
- Dependencies/integration: uses `imx-audmux.h` register macros/bindings, OF compatibles `fsl,imx21-audmux` and `fsl,imx31-audmux`, and is consumed by board/machine drivers like `imx-es8328` and `imx-sgtl5000`.
- Risks/study notes: state is global, so the code assumes one active AUDMUX instance/type. DT parsing treats `fsl,port-config` as a flat list and uses `-EOVERFLOW` as loop terminator from indexed property reads; that behavior is worth checking when studying OF helpers.
