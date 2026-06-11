# Research: sources/bpf-next/drivers/ptp/ptp_vmw.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/ptp/ptp_vmw.c`
- Purpose: minimal VMware virtual PTP clock driver that exposes host-provided time via a VMware hypercall and binds only when ACPI device `VMW0005` is present on VMware x86 guests.
- Important symbols: `ptp_vmw_pclk_read()` wraps `vmware_hypercall3(VMWARE_CMD_PCLK_GETTIME)` and returns a 64-bit nanosecond value; `ptp_vmw_clock_info` implements only `gettime64`, with all adjustment/set/enable callbacks returning `-EOPNOTSUPP`.
- Dependencies/integration: uses ACPI platform probing, `x86_hyper_type` gating in `ptp_vmw_init()`, and the kernel PTP core via `ptp_clock_register()`/`ptp_clock_unregister()`.
- Risks: global singleton pointers (`ptp_vmw_clock`, `ptp_vmw_acpi_device`) imply one-device assumptions; no time adjustment support; hypercall failure collapses to `-EIO`; init returns bare `-1` instead of a named errno.
- Study notes: this is read-only PTP plumbing with almost all policy delegated to VMware firmware/hypervisor behavior.
