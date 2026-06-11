# Research: sources/bpf-next/drivers/md/dm-vdo/logger.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/logger.h`
- Purpose: logging API/macros for dm-vdo.
- Important symbols/config:
  - Log levels map to kernel `LOGLEVEL_*`; `VDO_LOG_DEFAULT` is info.
  - Prefix macros: `DM_MSG_PREFIX`, `VDO_LOGGING_MODULE_NAME`.
  - Rate-limit macro: `vdo_log_ratelimit`.
  - Convenience macros for debug/info/warn/error/fatal and strerror-logging variants.
- Dependencies/integration:
  - Requires kernel ratelimit/device-mapper headers.
- Risks:
  - Logging functions are documented as preserving caller `errno`, important for error-path use.
- Study notes:
  - `vdo_log_embedded_message()` is the lower-level formatter used by both plain and strerror logging.
