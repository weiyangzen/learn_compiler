# Research: sources/bpf-next/arch/um/drivers/hostaudio_kern.c

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/hostaudio_kern.c`
Purpose: host audio relay exposing `/dev/dsp` and `/dev/mixer` inside UML by proxying to host OSS devices.

Important symbols/configuration: module params/boot args `dsp` and `mixer`; `hostaudio_*` file ops proxy reads/writes/ioctls to host fds; `hostmixer_*` does mixer ioctl/open/release; module init registers sound DSP and mixer devices.

Dependencies/integration: depends on old OSS sound interfaces and `os_open_file`/`os_ioctl_generic`/`os_read_file`/`os_write_file`.

Risks/study notes: `hostmixer_open_mixdev()` logs `dsp` rather than `mixer` on failure, which looks like a bug. In the same function, `state->fd` is never assigned before `file->private_data = state`, so `hostmixer_release()` would close an uninitialized fd. This file deserves close review if audio matters.
