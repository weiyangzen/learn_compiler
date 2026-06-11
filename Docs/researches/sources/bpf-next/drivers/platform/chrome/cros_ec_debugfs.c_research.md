# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_debugfs.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_debugfs.c`
Debugfs companion for ChromeOS ECs: it exposes console logs via a polled circular buffer, panic info as a blob, PD port status, uptime, and writable suspend timeout state. Key symbols are `struct cros_ec_debugfs`, `cros_ec_console_log_work()`, `cros_ec_get_panicinfo()`, and the panic notifier hook. It integrates with the EC command layer, delayed work, debugfs, and the EC panic notifier. Risks/study notes: the remove path does not unregister `notifier_panic`, which can leave a stale notifier registration; the log waitqueue is file-global, so multiple devices share wakeups.
