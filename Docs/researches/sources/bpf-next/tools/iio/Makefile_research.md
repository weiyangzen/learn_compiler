# Research: sources/bpf-next/tools/iio/Makefile

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/iio/Makefile`
- Builds the three IIO userspace tools: `iio_event_monitor`, `lsiio`, and `iio_generic_buffer`. Like the GPIO Makefile, it symlinks selected UAPI headers into `$(OUTPUT)include/linux/iio` and drives per-target sub-builds through `tools/build/Makefile.include`.
- Important configuration: `prepare` links `buffer.h`, `events.h`, and `types.h`; `iio_utils` is a shared intermediate object for all three binaries. `bindir` defaults to `/usr/bin`.
- Integration note: build-time dependency on generated UAPI headers is explicit, and runtime dependencies are sysfs plus `/dev/iio:*` char devices.
