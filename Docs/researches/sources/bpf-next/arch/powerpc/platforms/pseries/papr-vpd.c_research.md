# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-vpd.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-vpd.c`
- Purpose: implements `/dev/papr-vpd`, where `PAPR_VPD_IOC_CREATE_HANDLE` snapshots VPD for a user-supplied location code into an fd-backed immutable blob for later reads.
- Key symbols/config: `rtas_ibm_get_vpd()` wraps `ibm,get-vpd`, handling retry/busy states and sequence progression; `vpd_sequence_begin/end/fill_work_area()` adapt that call pattern to the generic `papr_rtas_sequence` blob generator.
- Dependencies/integration/risk: relies on `papr-rtas-common.h`, `papr_rtas_setup_file_interface()`, shared `rtas_ibm_get_vpd_lock`, and 4K RTAS work areas. Main safety points are location-code termination validation, single-sequence serialization, and a WARN path if firmware claims it wrote past the work-area size.
