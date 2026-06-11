# Research: sources/bpf-next/drivers/staging/media/ipu3/ipu3-css.h

Source group: `group-003336-9eb4cbc15b87`
Grouped report: `Docs/researches/groups/group-003336-9eb4cbc15b87_research.md`

## `sources/bpf-next/drivers/staging/media/ipu3/ipu3-css.h`
Purpose: primary public interface and core data structures for the CSS subsystem.

Important symbols/configuration:
- Queue IDs: `IPU3_CSS_QUEUE_IN`, `..._OUT`, `..._VF`, `..._STAT_3A`, plus params queue constant.
- Rect IDs: effective, BDS, envelope, GDC.
- `enum imgu_css_pipe_id` distinguishes preview/copy/video/capture/etc.
- `struct imgu_css_buffer` is the host-side buffer tracking object.
- `struct imgu_css_format`, `struct imgu_css_queue`, and `struct imgu_css_pipe` capture format state, queued buffers, binary-specific allocations, aux frames, and parameter pools.
- `struct imgu_css` owns device/MMIO/firmware handles, binaries, pipe array, and enabled-pipe bitmap.
- Inline helpers `imgu_css_buf_state()` and `imgu_css_buf_init()`.

Dependencies:
- Pulls in V4L2 types, ABI types from `ipu3-abi.h`, and pool definitions from `ipu3-css-pool.h`.

Integration role:
- Shared contract for nearly all other files in this subset; `ipu3-css.c` fills/manipulates these structures, parameter code reads them, and DMA/pool layers allocate memory for them.

Risks:
- `IPU3_CSS_QUEUES` includes a params queue slot, but much of the runtime logic handles only a subset of queues explicitly; readers need to track which queue arrays are firmware-facing vs host bookkeeping.
- Many arrays are dimensioned by ABI constants; mismatches with firmware expectations would be catastrophic.

Study notes:
- `struct imgu_css_pipe` is the best summary of per-pipeline state ownership in this driver.
