# Research: sources/bpf-next/tools/power/x86/intel-speed-select/hfi-events.c

Source group: `group-004566-ad41d61ccd3c`
Grouped report: `Docs/researches/groups/group-004566-ad41d61ccd3c_research.md`

## `sources/bpf-next/tools/power/x86/intel-speed-select/hfi-events.c`
- Purpose: generic-netlink listener for Intel HFI-related thermal events. On CPU capability change events, it converts netlink payloads into `perf_cap` records and triggers Speed Select processing via `process_level_change()`.
- Important symbols:
  - `struct hfi_event_data drv`: global netlink socket/callback holder.
  - `send_and_recv_msgs()`: common libnl request/reply loop with cloned callbacks and custom ACK/finish/error handlers.
  - `nl_get_multicast_id()`: resolves the multicast group id for a family/group pair via `nlctrl`.
  - `handle_event()`: decodes `THERMAL_GENL_EVENT_CPU_CAPABILITY_CHANGE` messages and extracts repeating triples of CPU/perf/eff values from `THERMAL_GENL_ATTR_CPU_CAPABILITY`.
  - `process_hfi_event()`: wraps visible event data in `isst_id` and calls `process_level_change()`.
  - `hfi_main()`: main event loop; checks CPU HFI support, sets up libnl, subscribes to the thermal multicast group, then blocks in `nl_recvmsgs()`.
  - `hfi_exit()`: asynchronous stop hook via `_hfi_exit`.
- Dependencies:
  - libnl generic netlink APIs (`genl_connect`, `nl_recvmsgs`, callback registration, family/group resolution).
  - Linux UAPI `linux/thermal.h` for thermal generic-netlink constants.
  - Local `isst.h` for `debug_printf`, `set_isst_id`, `process_level_change`, `BIT`, and the CPUID helper environment.
- Integration role: event-driven sidecar for the broader `intel-speed-select` toolset. It reacts to out-of-band HFI capability updates instead of polling.
- Behavior details:
  - `check_hf_suport()` uses `__cpuid(6, ...)` and `BIT(19)` to gate runtime support.
  - Sequence checking is disabled with `seq_check_handler()` returning `NL_OK`, which is typical for multicast/event streams.
  - `family_handler()` walks nested multicast group attributes from `CTRL_CMD_GETFAMILY` replies to find the desired thermal event group id.
- Risks and sharp edges:
  - `handle_event()` assumes `THERMAL_GENL_ATTR_CPU_CAPABILITY` contains attributes in strict CPU/perf/eff order; it does not validate attribute types beyond positional indexing.
  - Error cleanup is partial; comments explicitly note missing callback/socket teardown coverage from the netlink library usage.
  - `check_hf_suport()` is misspelled and only checks a CPUID bit, not broader kernel/userspace readiness.
  - Global mutable state (`drv`, `_hfi_exit`) means library-style reuse would be awkward.
- Study notes: follow `hfi_main()` first, then `nl_get_multicast_id()` and `handle_event()`. The real domain behavior after event receipt lives behind `process_level_change()` in `isst.h`/related code, which is not shown here.
