# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ptp.c

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ptp.c`
- Purpose: VF-side PTP support centered on indirect PHC reads over virtchnl, Rx hardware timestamp enablement, and PTP clock registration with the kernel PTP subsystem.
- Important symbols: `iavf_ptp_set_timestamp_mode()` only accepts `HWTSTAMP_TX_OFF` and maps any supported Rx request to `HWTSTAMP_FILTER_ALL`; `iavf_ptp_cap_supported()` gates all behavior on negotiated PF capabilities; `iavf_read_phc_indirect()` waits up to `HZ` for a `VIRTCHNL_OP_1588_PTP_GET_TIME` reply; `iavf_ptp_extend_32b_timestamp()` reconstructs 64-bit nanoseconds from 32-bit hardware timestamps plus cached PHC time.
- Dependencies/configuration: built around `CONFIG_PTP_1588_CLOCK`, `virtchnl` PTP opcodes/caps, `ptp_clock_kernel`, wait queues, delayed work, and `adapter->ptp` state populated elsewhere.
- Integration role: registers `ptp_clock_info`, attaches `adapter->ptp` to each Rx ring so Rx completion can extend timestamps, and queues PTP AQ commands for `iavf_virtchnl_send_ptp_cmd()` in `iavf_virtchnl.c`.
- Risks: no Tx timestamping or PHC settime support (`-EOPNOTSUPP`); indirect PHC reads are explicitly high-latency; correctness of 32->64-bit extension depends on `cached_phc_time` being refreshed within about 1 second; `extack` is accepted but unused.
- Study notes: follow the end-to-end path `iavf_ptp_init()` -> `ptp_schedule_worker()` -> `iavf_ptp_cache_phc_time()` and pair it with `VIRTCHNL_OP_1588_PTP_GET_TIME` completion handling in `iavf_virtchnl.c`.
