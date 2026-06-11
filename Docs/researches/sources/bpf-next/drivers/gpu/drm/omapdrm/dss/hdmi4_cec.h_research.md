# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.h

Source group: `group-001756-cfb12d76b6bf`
Grouped report: `Docs/researches/groups/group-001756-cfb12d76b6bf_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.h`
- Purpose: small feature-gated public interface for HDMI4 CEC support.
- Important symbols: `hdmi4_cec_set_phys_addr`, `hdmi4_cec_irq`, `hdmi4_cec_init`, `hdmi4_cec_uninit`, plus `#ifdef CONFIG_OMAP4_DSS_HDMI_CEC` stub fallbacks.
- Dependencies: forward declarations only; real implementation lives in `hdmi4_cec.c`.
- Integration role: allows `hdmi4.c` to call into CEC support unconditionally while collapsing to no-ops when CEC is disabled in Kconfig.
- Risks: silent stub behavior means call sites must not assume CEC exists; feature absence is compile-time, not runtime-detectable here.
- Study notes: mostly useful to understand optionality and call surface, not behavior.
