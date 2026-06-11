# Research: sources/bpf-next/drivers/thunderbolt/usb4.c

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/thunderbolt/usb4.c`
Purpose: core USB4/Thunderbolt router and port operations layer. It wraps low-level config-space and sideband transactions into higher-level services for router setup, wake/sleep, NVM/DROM access, retimer management, bandwidth/credit handling, DP resource control, USB3/PCIe adapter tuning, and asymmetric link changes.

Important symbols/configuration: `USB4_DATA_DWORDS` caps router/sideband payloads at 16 dwords; `usb4_native_switch_op()` and `__usb4_switch_op()` are the central router-op path, optionally delegating through `sw->tb->cm_ops->usb4_switch_op`; `usb4_port_sb_read()/write()/op()` implement USB4 sideband register access and opcode polling; `usb4_switch_*nvm*` and `usb4_port_retimer_*nvm*` implement firmware read/write/authentication flows; `usb4_switch_credits_init()` parses buffer-allocation metadata into `sw->{max,min}_*credits`; DP/USB3/PCIe helpers program adapter capability/status registers (`ADP_DP_*`, `ADP_USB3_*`, `ADP_PCIE_*`).

Dependencies: heavily depends on `tb.h`/`sb_regs.h` register definitions, `tb_sw_read/write`, `tb_port_read/write`, `tb_switch_wait_for_bit`, `tb_nvm_read_data`/`tb_nvm_write_data`, ACPI policy helpers (`tb_acpi_may_tunnel_*`, retimer power helpers elsewhere), PM helpers, and `usb4_port_device_add/remove()` from the companion port-device file.

Integration role: this is the implementation backbone for USB4-specific behavior used by switch enumeration, tunnel setup, sysfs-visible USB4 port devices, retimer firmware tooling, and XDomain link typing (`link_is_usb4()` feeds `usb4_port_configure_xdomain()`).

Risks: many paths require the caller to ensure correct topology state and locking; timeouts are hard-coded and failures degrade to generic `-EIO`/`-ETIMEDOUT`; NVM authenticate status must be fetched before any other router op or status is lost; several helpers silently treat unsupported proxy paths as native fallback; capability checks are inconsistent across families, so wrong-port callers get `-EINVAL` or false negatives rather than strong diagnostics.

Study notes: follow `usb4_switch_setup()`, `usb4_switch_configuration_valid()`, and credit/bandwidth helpers together with tunnel/path code to understand how policy becomes hardware programming. Retimer flows split between “router offline/online”, sideband opcodes, and NVM helpers.
