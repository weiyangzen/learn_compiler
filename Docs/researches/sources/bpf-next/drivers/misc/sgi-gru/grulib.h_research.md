# Research: sources/bpf-next/drivers/misc/sgi-gru/grulib.h

Source group: `group-002310-8fc78738bdc5`
Grouped report: `Docs/researches/groups/group-002310-8fc78738bdc5_research.md`

## `sources/bpf-next/drivers/misc/sgi-gru/grulib.h`
- Purpose: user/kernel shared GRU control definitions, mainly ioctl numbers and request/response structures for context management, exception detail, dumps, statistics, and test hooks.
- Important symbols/config: device naming macros `GRU_BASENAME`/`GRU_FULLNAME`, ioctl namespace `GRU_IOCTL_NUM`, ioctl commands like `GRU_CREATE_CONTEXT`, `GRU_SET_CONTEXT_OPTION`, `GRU_USER_CALL_OS`, `GRU_KTEST`, and request structs such as `gru_create_context_req`, `gru_set_context_option_req`, `gru_dump_chiplet_state_req`, `gru_config_info`.
- Dependencies: depends on GRU architectural types from `gru.h` like `struct gru_gseg_statistics`; intended for both driver internals and userspace-facing ioctl marshalling.
- Integration role: defines the stable control-plane boundary for `/dev/gru`.
- Risks: ioctl numbers and struct layouts are ABI-sensitive; comments mark some interfaces as temporary/testing-oriented, so semantics may be historical rather than polished.
- Study notes: the file mixes production ioctls with explicit test/emulator helpers, which is useful when separating true ABI from debug-only control paths.
