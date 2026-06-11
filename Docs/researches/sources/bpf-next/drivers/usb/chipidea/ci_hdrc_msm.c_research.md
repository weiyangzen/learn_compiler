# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_msm.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_msm.c`
- Purpose: Qualcomm MSM glue driver with vendor-register PHY setup, core/fs/iface clocks, reset-controller exposure, optional PHY muxing, and child `ci_hdrc` creation.
- Important symbols: MSM vendor register offsets/bits, `ci_hdrc_msm_por_reset()`, `ci_hdrc_msm_notify_event()`, `ci_hdrc_msm_mux_phy()`, `ci_hdrc_msm_probe()/remove()`.
- Dependencies/integration: uses `ci.h` low-level helpers during `CI_HDRC_CONTROLLER_RESET_EVENT`, participates in extcon/role-switch session-valid override, and exports a reset-controller with two reset lines.
- Risks/study notes: probe manually toggles clocks and reset ordering before child creation. Notify-event logic powers/initializes the PHY on reset and tears it down on stop, so platform data must advertise `CI_HDRC_OVERRIDE_PHY_CONTROL` consistently.
