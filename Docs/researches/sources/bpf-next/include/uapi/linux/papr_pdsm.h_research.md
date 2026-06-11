# Research: sources/bpf-next/include/uapi/linux/papr_pdsm.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/papr_pdsm.h`
Purpose: packed libnvdimm/libndctl PAPR-specific DSM envelope and payload ABI. Key pieces are payload sizing constants, health/smart-inject structs, `enum papr_pdsm`, the `union nd_pdsm_payload`, and final packed exchange struct `nd_pkg_pdsm`, with dependency on `<linux/ndctl.h>`. Risks/study: layout is explicitly envelope-driven and `__packed`, so any reader must honor exact sizes/offsets and dispatch payload interpretation strictly from `nd_command`.
