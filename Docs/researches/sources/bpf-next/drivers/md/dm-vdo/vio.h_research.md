# Research: sources/bpf-next/drivers/md/dm-vdo/vio.h

Source group: `group-002091-643f69226950`
Grouped report: `Docs/researches/groups/group-002091-643f69226950_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/vio.h`
- Purpose: VIO interface/header defining pooled VIO layout, core helpers, inline continuations, and the public pool API.
- Important symbols/configuration: `MAX_BLOCKS_PER_VIO` derives from `BIO_MAX_VECS`; `struct pooled_vio`; `as_vio()` casts from `vdo_completion`; `get_vio_bio_zone_thread_id()` and `assert_vio_in_bio_zone()` encode bio-zone thread routing; `initialize_vio()` enforces single-block `VIO_TYPE_DATA`.
- Inline execution helpers: `continue_vio()` stores failures then enqueues the completion; `continue_vio_after_io()` accounts completed bios, switches callback/thread, and converts `bi_status` to errno.
- Dependencies: imports `completion.h`, `constants.h`, `types.h`, and `vdo.h`, so it sits at the center of VDO completion/threading semantics.
- Integration role: consumer-facing contract for all code that creates, resets, submits, or resumes VIOs. Higher layers rely on these helpers instead of manipulating bios/completions directly.
- Risks: this header includes `vdo.h` and is also included from VDO code, so layering is tight; misuse of inline helpers can violate queue/thread expectations without compiler enforcement.
- Study notes: `continue_vio_after_io()` is the key bridge from Linux bio completion into VDO’s completion scheduler.
