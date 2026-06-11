# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-debug.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-debug.h`
- Provides the logging macro layer, debug-level bit assignments, newline-enforcing compile-time checks, ratelimited variants, hex-dump helpers, and public prototypes for the underlying emitters. `iwl_have_debug_level()` gates debug logging off module parameters when enabled.
- This header is used pervasively across the driver and encodes the expected logging style. Risks/study points: format strings must be compile-time strings ending in `\n` due to `CHECK_FOR_NEWLINE`, debug macros degrade to trace-only or no-op depending on config, and error/debug classification is done through bitmasks rather than separate APIs.
