# Research: sources/bpf-next/drivers/android/Makefile

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/android/Makefile`
Purpose: Build rules for Android Binder-related code.

Important symbols/configuration: Adds `-I$(src)` for trace event includes. `binderfs.o` builds with `CONFIG_ANDROID_BINDERFS`. The C Binder stack is `binder.o binder_alloc.o binder_netlink.o` under `CONFIG_ANDROID_BINDER_IPC`. KUnit tests live under `tests/`. Rust Binder builds from the `binder/` subdirectory under `CONFIG_ANDROID_BINDER_IPC_RUST`.

Dependencies: Mirrors Kconfig split between C Binder, binderfs, tests, and Rust Binder.

Integration role: Shows that binderfs is built as a separate object atop the C Binder driver and that Rust Binder has its own subtree rather than sharing the C objects.

Risks: None here, but the object layout reinforces the implementation split and likely divergence between C and Rust feature coverage.

Study notes: The trace include flag is a reminder that Binder tracepoint headers are local to this directory.
