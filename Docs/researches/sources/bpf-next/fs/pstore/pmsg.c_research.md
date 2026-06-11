# Research: sources/bpf-next/fs/pstore/pmsg.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/pmsg.c`
- Purpose: exposes `/dev/pmsg0` so userspace can persist arbitrary log messages into the current pstore backend.
- Important symbols: `write_pmsg()` creates a `PSTORE_TYPE_PMSG` record and delegates to `psinfo->write_user`; registration helpers `pstore_register_pmsg()` / `pstore_unregister_pmsg()` create/destroy the char device and class.
- Dependencies/config: enabled by `CONFIG_PSTORE_PMSG`, depends on a registered backend and standard char-device/device-model helpers.
- Integration role: lightweight frontend activated by `platform.c` when backend flags include `PSTORE_FLAGS_PMSG`.
- Risks: serialization is only a coarse `pmsg_lock`; registration assumes exclusive device/class names; if no backend is active, callers rely on higher-level registration discipline.
- Study notes: unlike dmesg/console, this path uses backend `write_user()` to avoid premature kernel copying when backend supports it.
