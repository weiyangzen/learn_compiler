# Research: sources/bpf-next/arch/powerpc/platforms/83xx/usb_831x.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/usb_831x.c`
- Purpose/role: early SOC USB setup for MPC831x-family parts; configures SCCR clocking, pin mux for ULPI, and the USB controller control register based on DT `phy_type`/`dr_mode`.
- Key symbols/deps: `mpc831x_usb_cfg()`, `get_immrbase()`, `MPC83XX_*`/`MPC8315_*`/`MPC8308_*` pinmux masks from `mpc83xx.h`, DT nodes `"fsl-usb2-dr"` and IMMR compatibles.
- Risks/study notes: visible lifetime bug risk: `immr_node` is `of_node_put()` before later `of_device_is_compatible()` checks, so code appears to use a released node pointer; UTMI/ULPI handling is DT-driven and unsupported types fail with warning.
