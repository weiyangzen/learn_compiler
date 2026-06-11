# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_hwinfo.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_hwinfo.c`
- Purpose: fetches, validates, and parses the firmware-built HWInfo table stored in MU memory.
- Important symbols/configuration: version constants for HWInfo v1/v2, update-in-progress bit, CRC validation, packed key/value walking for v2 format; `nfp_hwinfo_read()` performs retry-and-validate; `nfp_hwinfo_lookup()` scans packed strings.
- Dependencies/integration: uses CPP reads plus the resource-table API to find `NFP_RESOURCE_NFP_HWINFO`, with a hard-coded fallback MU location if the resource is absent.
- Risks: only v2 format is accepted by this visible code path; updating tables are retried for up to 20 seconds. Parsing assumes correctly NUL-terminated packed strings after CRC passes.
- Study notes: useful example of higher-level firmware metadata retrieval layered over CPP/resource primitives.
