# Research: sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_hpd.c

Source group: `group-001720-a7c14dbabc3b`
Grouped report: `Docs/researches/groups/group-001720-a7c14dbabc3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/hdmi/hdmi_hpd.c`
- Purpose: HDMI hotplug detect control, IRQ handling, PHY reset, and connector presence detection.
- Important symbols: `msm_hdmi_hpd_enable()` powers runtime PM, resets PHY, enables HPD interrupt/debounce, and toggles HPD sense; `msm_hdmi_hpd_disable()` disables IRQs and restores mode; `msm_hdmi_hpd_irq()` ACKs/re-arms edge handling and queues `hpd_work`; `msm_hdmi_bridge_detect()` reconciles GPIO vs register state.
- Dependencies: DRM bridge API, runtime PM, GPIO descriptors, `state_mutex`, `reg_lock`, and low-level HDMI register access.
- Integration role: front-end cable detection path for the HDMI bridge. It decides when userspace sees connector connect/disconnect events.
- Risks: detection intentionally trusts GPIO more than hardware status if they disagree, which hides underlying inconsistency rather than resolving it. `detect_reg()` runtime-PM roundtrip happens on each check. Retry loop in `msm_hdmi_bridge_detect()` busy-waits with `mdelay(10)`.
- Study notes: separate “event path” (`*_irq`) from “state sampling path” (`detect_reg/detect_gpio`). PHY reset polarity depends on two hardware-defined “reset low” bits.
