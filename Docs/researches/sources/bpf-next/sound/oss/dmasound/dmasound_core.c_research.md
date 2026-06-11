# Research: sources/bpf-next/sound/oss/dmasound/dmasound_core.c

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/oss/dmasound/dmasound_core.c`
Purpose: machine-independent OSS DMA sound core for m68k-era backends. It owns `/dev/dsp`, `/dev/audio`, `/dev/mixer`, `/dev/sndstat`, buffer lifecycle, ioctl handling, shared playback settings, and module/global exports used by low-level drivers.

Important symbols/configuration: `struct sound_settings dmasound`, exported `dmasound_init()/dmasound_deinit()`, `dmasound_write_sq`, module params `dmasound_catchRadius`, `numWriteBufs`, `writeBufSize`, and core revisions `DMASOUND_CORE_REVISION/EDITION`. `sound_set_*()` updates soft settings; `sound_copy_translate()` dispatches through `TRANS` conversion hooks. Queue state lives in `write_sq`/`struct sound_queue`, with fragment control via `sq_setup()` and `set_queue_frags()`.

Dependencies/integration: depends heavily on `dmasound.h` abstractions, especially `dmasound.mach.*` callbacks for DMA alloc/free, IRQ init/cleanup, playback start, format/volume programming, mixer hooks, and per-machine queue setup. The low-level backends provide translations and hardware defaults; this file exposes the common OSS-facing behavior.

Risks: comments already acknowledge racey shared-resource ownership and queue locking. `sq_open2()` and shared-owner logic are minimally synchronized. `state_open()` uses repeated `sprintf()` into a fixed 768-byte buffer and only detects overflow after writing. `sq_poll()` returns a negative setup error through a `__poll_t`-typed function. Boot-parameter parsing references `catchRadius` while the visible module param/export name is `dmasound_catchRadius`, so correctness depends on unseen aliases/macros.

Study notes: the file is best read as three layers: OSS file ops, queue engine, then registration/setup. The core assumes one active write queue and defers almost all hardware semantics to `dmasound.mach`, so backend behavior is defined by how Paula/Q40/etc. fill that interface.
