# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/user_pages.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_pages.c`
- Purpose: centralizes page-pinning policy and wrappers around long-term GUP pin/unpin for HFI1 user buffers.
- Important symbols/configuration: module parameter `cache_size` in MB, `hfi1_can_pin_pages()`, `hfi1_acquire_user_pages()`, and `hfi1_release_user_pages()`.
- Dependencies: Linux MM/GUP APIs, `mm->pinned_vm`, `RLIMIT_MEMLOCK`, `CAP_IPC_LOCK`, and `hfi.h` for device/context counts.
- Integration role: shared policy layer used by buffer-caching features such as expected receive and user SDMA pinning, enforcing both global cache-size and RLIMIT-based limits before pages are pinned.
- Risks/study notes: the per-context RLIMIT heuristic assumes one cache per context and one process effectively owning the context; the comment explicitly calls out reduced effectiveness if multiple contexts or processes share usage unevenly.
