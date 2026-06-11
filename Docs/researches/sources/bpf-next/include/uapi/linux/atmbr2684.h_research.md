# Research: sources/bpf-next/include/uapi/linux/atmbr2684.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmbr2684.h`
- Purpose: RFC 1483/2684 bridged/routed ATM backend configuration ABI.
- Important symbols/configuration: media/FCS/encapsulation/payload constants; device creation `struct atm_newif_br2684`; interface selector `struct br2684_if_spec`; backend attach config `struct atm_backend_br2684`; experimental filter structs and `BR2684_SETFILT`.
- Dependencies/integration: layered on the generic ATM backend model (`ATM_SETBACKEND`, `ATM_NEWBACKENDIF`) and socket/address types.
- Risks: multiple mode axes interact: media, encapsulation, FCS handling, routed vs bridged. Some fields are documented as unsupported but still ABI-visible.
- Study notes: start with `atm_backend_br2684`; that is the main userspace attach contract.
