# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ptp.h

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ptp.h`
- Purpose: public PTP interface for the iavf driver, plus no-op stubs when PTP support is compiled out.
- Important symbols: `IAVF_PTP_40B_TSTAMP_VALID` marks valid flex-descriptor timestamps; exported APIs include init/release/cap processing, virtchnl PTP command sending, timestamp config, and 32-bit timestamp extension.
- Dependencies/configuration: all real declarations are behind `IS_ENABLED(CONFIG_PTP_1588_CLOCK)`; fallback inline stubs keep callers buildable without `#ifdef` clutter.
- Integration role: consumed by Rx/Tx code and virtchnl code to share PTP helpers without direct knowledge of implementation details.
- Risks: stubbed `iavf_ptp_set_ts_config()` returns `-1` instead of a standard errno constant, and stubbed `iavf_ptp_extend_32b_timestamp()` returns `0`, so call sites must already be capability-gated.
- Study notes: this header is the compile-time contract that makes PTP optional while keeping runtime call sites simple.
