# Research: sources/bpf-next/include/uapi/linux/atmapi.h

Source group: `group-003865-d170ec092894`
Grouped report: `Docs/researches/groups/group-003865-d170ec092894_research.md`

## `sources/bpf-next/include/uapi/linux/atmapi.h`
- Purpose: small ATM API compatibility shim.
- Important symbols/configuration: `__ATM_API_ALIGN` for sparc/ia64 alignment requirements; opaque kernel-pointer transport type `atm_kptr_t`.
- Dependencies/integration: included by nearly every ATM UAPI header to normalize layout.
- Risks: the opaque 8-byte pointer wrapper is deliberate; code must not assume native pointer types.
- Study notes: this header is foundational for ATM ABI layout correctness.
