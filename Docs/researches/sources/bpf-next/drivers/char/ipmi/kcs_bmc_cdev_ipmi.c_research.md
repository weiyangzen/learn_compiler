# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc_cdev_ipmi.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_cdev_ipmi.c`
- Purpose: userspace-facing IPMI-over-KCS BMC consumer that exposes each KCS channel as a misc char device.
- Important symbols: `struct kcs_bmc_ipmi` holds protocol phase, error code, input/output buffers, wait queue, and backing `miscdevice`; `enum kcs_ipmi_phases` models KCS write/read/abort/error handling.
- Protocol logic: interrupt callback `kcs_bmc_ipmi_event()` inspects IBF/CMD-DAT and dispatches to `kcs_bmc_ipmi_handle_cmd()` or `..._handle_data()`; reads collect a full host request and transition to `KCS_PHASE_WAIT_READ`; writes install the response and start `KCS_PHASE_READ`.
- User interface: `open()` claims the KCS device, `read()` blocks until a host request is complete, `write()` submits the IPMI response, and `ioctl()` supports `IPMI_BMC_IOCTL_SET_SMS_ATN`, `...CLEAR_SMS_ATN`, and `...FORCE_ABORT`.
- Dependencies/integration: registers itself as a `kcs_bmc_driver`; each discovered KCS device gets a `miscdevice` named `ipmi-kcs<channel>`.
- Risks/study notes: phase transitions are strict; out-of-sequence host behavior forces abort/error status. Buffer size is fixed at 1000 bytes, larger than normal IPMI payloads, mainly for safety margin.
