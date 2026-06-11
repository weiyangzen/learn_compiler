# Research: sources/bpf-next/arch/powerpc/include/asm/rtas.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/rtas.h`
- Main RTAS interface header. It defines the RTAS function-handle namespace, standard return codes, event/error semantics, firmware log parsing helpers, global RTAS state, call entry points, synchronization objects, and pSeries-specific support hooks.
- Important symbols include `enum rtas_function_index` plus `RTAS_FN_*` handles, `rtas_function_token()`, `rtas_call()`, busy-delay helpers, error/event-class constants, section-ID constants for pSeries logs, `rtas_config_addr()`, and global buffers/locks such as `rtas_data_buf_lock`, `rtas_data_buf`, and several per-service mutexes.
- Dependencies are broad: mutex/spinlock/time/cpumask headers, `asm/page.h`, and `rtas-types.h`. Integration spans firmware invocation, power/reboot, RTC, PCI config via RTAS, hotplug/event-scan/error logging, and user RTAS syscall support.
- Risks/study notes: the API mixes generic tokens (`int token`) with typed handles (`rtas_fn_handle_t`), so call sites should prefer the typed layer; many helpers assume big-endian firmware payloads; global shared buffers and service-specific mutexes hint at serialization requirements around firmware calls.
