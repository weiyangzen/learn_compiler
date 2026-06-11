# Research: sources/bpf-next/fs/f2fs/iostat.h

Source group: `group-003580-e384b68b06ae`
Grouped report: `Docs/researches/groups/group-003580-e384b68b06ae_research.md`

## `sources/bpf-next/fs/f2fs/iostat.h`

Purpose: public interface for the F2FS iostat subsystem, including latency type definitions, context structs, lifecycle APIs, and no-op fallbacks when iostat support is disabled.

Important symbols/configuration:
- `enum iostat_lat_type` defines latency classes: `READ_IO`, `WRITE_SYNC_IO`, `WRITE_ASYNC_IO`.
- `NUM_PREALLOC_IOSTAT_CTXS`, `DEFAULT_IOSTAT_PERIOD_MS`, `MIN_IOSTAT_PERIOD_MS`, `MAX_IOSTAT_PERIOD_MS` control pool sizing and period bounds.
- `struct iostat_lat_info` stores cumulative latency totals, peaks, and bio counts indexed by latency type and `NR_PAGE_TYPE`.
- `struct bio_iostat_ctx` is the submission/completion cookie stored in `bio->bi_private`.
- Inline helpers `iostat_update_submit_ctx()` and `get_post_read_ctx()` are part of the fast path.
- `#ifdef CONFIG_F2FS_IOSTAT` switches between real declarations and stubbed inline no-ops.

Dependencies:
- Relies on F2FS core types such as `struct f2fs_sb_info`, `enum iostat_type`, `enum page_type`, and `NR_PAGE_TYPE`.
- Uses `struct bio`, `struct folio`, `struct inode`, `struct seq_file`, and opaque `struct bio_post_read_ctx`.

Integration role:
- Header contract between I/O submission/completion code and the implementation in `iostat.c`.
- Provides compile-time elimination of the subsystem when `CONFIG_F2FS_IOSTAT` is off without forcing callsite `#ifdef`s.

Risks:
- `get_post_read_ctx()` returns different underlying meanings depending on config: wrapped context when enabled, raw `bio->bi_private` when disabled. Callers must follow the documented convention.
- `iostat_update_submit_ctx()` assumes `bio->bi_private` already contains a valid `bio_iostat_ctx`.

Study notes:
- This header is the best map of the feature boundary: initialization, update hooks, and completion hooks.
- The stub branch is important for reasoning about callsites shared across kernels/builds.
