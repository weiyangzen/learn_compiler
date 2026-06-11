# Research: sources/bpf-next/include/uapi/linux/atmdev.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmdev.h`
- Purpose: ATM device/driver management ABI: interface ioctls, statistics, loopback modes, backend IDs, and helper structs.
- Important symbols/configuration: line-rate macros (`ATM_OC3_PCR`, etc.), `struct atm_aal_stats`, `struct atm_dev_stats`, `struct atm_iobuf`, `struct atm_cirange`; large ioctl set `ATM_GET*`, `ATM_SET*`, `ATM_NEWBACKENDIF`, `ATM_ADDPARTY`; backend IDs (`RAW`, `PPP`, `BR2684`); loopback mode encoding macros and VC state text maps.
- Dependencies/integration: central management header over the ATM stack, dependent on `atm.h`, `atmioc.h`, `atmapi.h`.
- Risks: ioctl numbers span many subdomains; loopback encoding packs locality and layer into bit fields; various string/array buffers are caller-owned through `atm_iobuf`.
- Study notes: this is the control-plane counterpart to `atm.h`’s data-plane/QoS/addressing definitions.
