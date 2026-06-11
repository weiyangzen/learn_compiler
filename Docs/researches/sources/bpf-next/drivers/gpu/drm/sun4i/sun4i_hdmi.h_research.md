# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi.h

Source group: `group-001806-cbd446e31859`
Grouped report: `Docs/researches/groups/group-001806-cbd446e31859_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi.h`
- Purpose: hardware definitions and shared state for the sun4i/sun6i HDMI block, including DDC, TMDS, HPD, pad, PLL, and CEC register layout.
- Important symbols: extensive `SUN4I_HDMI_*` and `SUN6I_HDMI_*` register macros, `enum sun4i_hdmi_pkt_type`, `struct sun4i_hdmi_variant`, `struct sun4i_hdmi`, and factory declarations for DDC/TMDS/I2C helpers.
- Dependencies: DRM connector/encoder, regmap fields, Linux clocks/reset, CEC pin framework, I2C adapters.
- Integration role: common header for the HDMI implementation split across multiple files; variant struct abstracts substantial register-field differences between SoC generations.
- Risks: the DDC variant abstraction is dense and easy to misuse because field semantics differ subtly, including FIFO-threshold inclusivity and FIFO direction presence.
- Study notes: this header is effectively the HDMI block’s hardware specification in code form; DDC and TMDS clocks are modeled as clocks created by the driver rather than simple fixed parents.
