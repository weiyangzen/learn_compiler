# Research: sources/binutils-gdb/gdb/buffered-streams.c

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/buffered-streams.c`
- Purpose: Implements chronological buffering across multiple `ui_file` streams so mixed stdout/stderr/log/ui_out output can be replayed in original order.
- Important symbols/configuration:
  - `buffer_group::output_unit::flush` replays one buffered message/wrap/flush action.
  - `buffer_group::write` splits incoming output by line and coalesces adjacent writes to the same stream when possible.
  - `buffer_group::wrap_here` and `flush_here` record structural output operations.
  - `get_unbuffered` unwraps nested `buffering_file` layers.
  - `buffered_streams` constructor swaps global redirectable GDB streams and relevant `ui_out` streams to buffering wrappers; `remove_buffers` restores originals.
  - `buffer_group::flush` first removes the wrappers, then replays buffered output.
- Dependencies:
  - Depends on `ui_file`, `ui_out`, and global redirectable stream accessors from the GDB UI subsystem.
- Integration role:
  - Supports “run some function with buffered output, then flush in-order” behavior, used to avoid interleaving or premature emission across GDB output channels.
- Risks:
  - Buffering is global for the redirected standard streams during scope lifetime; unexpected nested use or stream redirection changes could be tricky.
  - `write`’s line-splitting logic treats the last character specially; callers relying on partial-line semantics need to understand how coalescing works.
  - Flushing after removing buffers avoids recursive buffering, but replay can still call arbitrary stream methods.
- Study notes:
  - The ordering guarantee comes from storing every stream event in one `m_buffered_output` vector, not from per-stream buffers.
