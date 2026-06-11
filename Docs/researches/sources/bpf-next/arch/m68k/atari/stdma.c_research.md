# Research: sources/bpf-next/arch/m68k/atari/stdma.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/stdma.c`
- Purpose: cooperative lock and shared IRQ dispatch for the Atari ST-DMA controller used by multiple devices.
- Important symbols: `stdma_try_lock()`, `stdma_lock()`, `stdma_release()`, `stdma_is_locked_by()`, `stdma_islocked()`, `stdma_init()`, and shared IRQ trampoline `stdma_int()`.
- Dependencies: wait queues, shared interrupt `IRQ_MFP_FDC`, and Atari IRQ registration.
- Integration role: serializes drivers sharing the ST-DMA hardware and forwards the shared interrupt to the current owner-supplied ISR.
- Risks/study notes: lock ownership is purely convention-based and tied to a single stored ISR pointer. `stdma_int()` ignores the return value of the delegated ISR and always returns `IRQ_HANDLED`. Clients must not call `stdma_lock()` from IRQ context.
