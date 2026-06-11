# Research: sources/bpf-next/drivers/usb/chipidea/usbmisc_imx.c

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/chipidea/usbmisc_imx.c`
Purpose: SoC-specific non-core USB register programming for i.MX/VF/S32 families: over-current polarity, wakeup sources, HSIC, ULPI mode, charger detection, power-loss recovery, and pullup/VBUS comparator quirks.

Important symbols/configuration:
- `struct usbmisc_ops` is the core dispatch table; per-SoC instances (`imx25_usbmisc_ops`, `imx6q_usbmisc_ops`, `imx7d_usbmisc_ops`, `imx95_usbmisc_ops`, etc.) define behavior.
- Public exported wrappers: `imx_usbmisc_init`, `imx_usbmisc_init_post`, `imx_usbmisc_hsic_set_connect`, `imx_usbmisc_charger_detection`, `imx_usbmisc_pullup`, `imx_usbmisc_suspend`, `imx_usbmisc_resume`.
- DT match table `usbmisc_imx_dt_ids` selects ops by compatible string.
- Charger-detection flow for i.MX7D is fully implemented here (`imx7d_charger_detection` plus primary/secondary/DCD helpers).

Dependencies/integration:
- Depends on `ci_hdrc_imx.h` for `struct imx_usbmisc_data`.
- Integrates with platform device probing, OF matching, PHY charger state fields, and ChipIdea/i.MX suspend-resume flows.
- Multiple functions expect board data flags like `disable_oc`, `oc_pol_configured`, `hsic`, `ulpi`, `ext_id`, `ext_vbus`, `available_role`.

Risks:
- Large matrix of SoC-specific register offsets and semantics; easy place for regressions when adding new compatibles.
- Several “power lost” checks rely on magic reset values (`0x30001000`) or unconditional `1` for S32G.
- Charger detection uses timed sleeps and direct PHY register sequencing; racey if other code touches the same registers.

Study notes:
- Best mental model: thin policy wrappers around register programming, selected by `compatible`.
- The exported API is what the rest of the i.MX ChipIdea glue likely consumes; this file does not own the controller, only its sideband registers.
- The 2025 NXP copyright line suggests active maintenance in newer SoC support areas.
