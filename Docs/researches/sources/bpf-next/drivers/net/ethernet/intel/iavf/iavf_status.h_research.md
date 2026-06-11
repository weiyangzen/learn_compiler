# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_status.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_status.h`
- Purpose: legacy driver-local status enum covering admin queue, firmware, resource, and parameter failures.
- Important symbols: `enum iavf_status` spans `IAVF_SUCCESS` through many negative internal error codes such as `IAVF_ERR_ADMIN_QUEUE_TIMEOUT`, `IAVF_ERR_NOT_READY`, and `IAVF_NOT_SUPPORTED`.
- Dependencies/configuration: standalone enum header, later translated to Linux errno by helper code not shown here.
- Integration role: `iavf_virtchnl.c` uses these status values for PF messaging and for logging via `iavf_stat_str()`/`iavf_status_to_errno()`.
- Risks: these are not Linux errno values even though they are negative; mixing them directly with kernel errno semantics would be easy to get wrong without conversion helpers.
- Study notes: keep separate the three status layers visible in this subset: `enum iavf_status`, Linux `-Exxx`, and `virtchnl_status_code`.
