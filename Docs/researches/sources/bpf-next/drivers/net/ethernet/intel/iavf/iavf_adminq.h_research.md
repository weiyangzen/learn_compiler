# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_adminq.h`
- Purpose: Admin Queue type definitions and lightweight helpers for the VF driver.
- Important symbols: `struct iavf_adminq_ring`, `struct iavf_asq_cmd_details`, `struct iavf_arq_event_info`, and `struct iavf_adminq_info`; `IAVF_ADMINQ_DESC()` / `IAVF_ADMINQ_DETAILS()` index raw descriptor and command-detail arrays.
- Dependencies/config: includes OS-dep, status, and AQ command headers; `iavf_aq_rc_to_posix()` translates firmware AQ return codes into kernel errno values, with explicit special handling for AQ timeout.
- Integration role: provides the in-memory layout shared by AQ init, send, and receive code, and the error-mapping helper likely used by higher-level control paths.
- Risks: ring metadata and descriptor-memory casting macros assume the ring buffers were allocated and typed exactly as expected; the AQ errno translation table must stay aligned with firmware error numbering.
- Study notes: pair this with `iavf_adminq.c`; the header is the structural view, while the `.c` file provides lifecycle and synchronization semantics.
