# Research: sources/bpf-next/drivers/staging/greybus/log.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/log.c`
- Purpose: Greybus log sink that accepts unsolicited log messages from a module and prints them with `dev_dbg()`.
- Important symbols: `struct gb_log`, `gb_log_request_handler()`, and the simple one-CPort probe/disconnect path.
- Configuration/protocol details: only `GB_LOG_TYPE_SEND_LOG` is supported; payload size and embedded `len` must match; messages are forcibly NUL-terminated in place before logging and are rejected above `GB_LOG_MAX_LEN`.
- Dependencies/integration: Greybus core and kernel logging only.
- Risks: logs are intentionally emitted at dynamic-debug level to reduce DoS potential, but a chatty device can still consume CPU/buffer space if debug is enabled; handler mutates request payload to terminate the string.
- Study notes: this is a very small protocol adapter and a good reference for minimal unsolicited-request Greybus drivers.
