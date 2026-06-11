# Research: sources/bpf-next/drivers/usb/typec/tcpm/wcove.c

Source group: `group-003464-05153046f824`
Grouped report: `Docs/researches/groups/group-003464-05153046f824_research.md`

## `sources/bpf-next/drivers/usb/typec/tcpm/wcove.c`
Purpose: hardware-specific TCPC adapter for the Whiskey Cove PMIC Type-C/PD PHY. It implements `struct tcpc_dev` on top of PMIC registers and ACPI `_DSM`, then hands policy off to generic TCPM.

Important symbols/configuration:
- `struct wcove_typec`: driver state holding `regmap`, cached `vbus`, ACPI GUID, embedded `tcpc_dev`, and attached `tcpm_port`.
- Register/bit definitions cover PHY mode, CC status, IRQs, RX/TX buffers, and PD config (`USBC_CONTROL*`, `USBC_IRQ*`, `USBC_RX*`, `USBC_TX*`, `USBC_PDCFG*`).
- TCPC callbacks:
  - init/control: `wcove_init()`, `wcove_set_cc()`, `wcove_set_polarity()`, `wcove_set_vbus()`, `wcove_set_vconn()`, `wcove_set_roles()`, `wcove_set_pd_rx()`, `wcove_start_toggling()`
  - status: `wcove_get_vbus()`, `wcove_get_cc()`
  - PD TX/RX: `wcove_pd_transmit()`, `wcove_read_rx_buffer()`
- ACPI integration: `wcove_typec_func()` invokes `_DSM` functions for driving VBUS, orientation, role, and VCONN using GUID `482383f0-2876-4e49-8685-db66211af037`.
- Static software-node capabilities: `src_pdo`, `snk_pdo`, `wcove_props` define a dual-role PD-capable port with fixed Joule-safe power settings.

Dependencies:
- Depends on ACPI, platform bus, Intel SoC PMIC MFD/regmap, and TCPM (`linux/usb/tcpm.h`).
- Uses a software fwnode to feed TCPM the PD/Type-C capabilities instead of firmware-supplied DT/ACPI data.

Integration role:
- This file is thin hardware glue: it converts PMIC IRQs into TCPM events (`tcpm_cc_change`, `tcpm_vbus_change`, `tcpm_pd_receive`, `tcpm_pd_hard_reset`, `tcpm_pd_transmit_complete`) and maps generic TCPM commands to PMIC operations.
- `wcove_typec_probe()` constructs the `tcpc_dev`, synthesizes capabilities, registers TCPM, then installs the threaded IRQ handler.

Risks:
- Feature coverage is limited. Only SOP receive path is wired; no visible SOP’/cable-plug support, no current-limit enforcement, no explicit TX discarded reporting.
- `wcove_set_vbus()` ignores the `sink` argument, so source/sink VBUS distinctions are delegated entirely to platform firmware behavior.
- RX length validation is incomplete (`FIXME` notes header/byte count consistency). Bad hardware input could be mishandled.
- IRQ handler mixes hardware status reads, TCPM event dispatch, and IRQ clearing under one mutex; ordering bugs could be subtle if hardware latches change mid-handler.
- Driver behavior depends on platform `_DSM` correctness; missing or odd firmware implementation will break role/orientation/VCONN control.

Study notes:
- Read `wcove_typec_probe()` first for the full integration pattern with TCPM.
- The IRQ handler is the main runtime bridge.
- Compare each `tcpc_dev` callback here against the expectations enforced by `tcpm_register_port()` in `tcpm.c`.
