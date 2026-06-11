# Research: sources/bpf-next/scripts/gdb/linux/cpus.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/cpus.py`
Per-CPU and current-task helper layer. Important symbols are `per_cpu()`, the cached CPU-mask iterators (`each_online_cpu()` etc.), `get_current_cpu()`, `get_current_task()` for x86/aarch64/riscv, and the exported command/functions `lx-cpus`, `lx_per_cpu`, `lx_per_cpu_ptr`, and `lx_current`. It depends on `utils` for architecture and gdbserver detection and on `tasks` for type resolution. Risks include unsupported architectures/servers, Python 3 integer-division style issues in mask iteration, and cache invalidation that relies on GDB event delivery.
