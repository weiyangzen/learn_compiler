# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_types.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_types.h`
- Purpose: PTP-specific driver state definitions introduced for the newer PTP support.
- Important symbols: `struct iavf_ptp_aq_cmd` is a flex-array queued virtchnl request; `struct iavf_ptp` holds wait queue, negotiated caps, `ptp_clock_info`, command list, cached PHC time, timestamp config, and synchronization primitives.
- Dependencies/configuration: uses `virtchnl` PTP types and kernel PTP clock APIs.
- Integration role: embedded into the adapter and referenced from Rx rings for timestamp extension and from virtchnl code for command queueing/completion.
- Risks: the file self-includes `"iavf_types.h"` under its own include guard, which is harmless because of the guard but looks suspicious and may be an accidental include typo; `phc_time_ready` is a single-bit flag coordinating waitqueue wakeups, so ordering with completions matters.
- Study notes: pair this state layout with `iavf_ptp.c` and the PTP branches in `iavf_virtchnl.c` to understand ownership and lifetime.
