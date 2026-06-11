# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pko-defs.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pko-defs.h`
- Purpose: low-level CSR definitions for Packet Output (PKO), including queue/port mapping memories, doorbell/debug state, engine inflight/storage counters, CRC support, loopback settings, throttling, and rate limiting.
- Important symbols: `CVMX_PKO_MEM_*` and `CVMX_PKO_REG_*` macros; unions such as `cvmx_pko_mem_queue_ptrs`, `cvmx_pko_mem_port_rate*`, `cvmx_pko_reg_flags`, `cvmx_pko_reg_error`, `cvmx_pko_reg_engine_*`, and `cvmx_pko_reg_loopback_*`.
- Dependencies/integration: same Cavium CSR infrastructure as the other `*-defs.h` files; this header is the typed hardware contract consumed by `cvmx-pko.h` and any lower-level PKO implementation.
- Risks/study notes: debug registers are heavily overloaded by chip family, often with unrelated meanings in the same register number; queue/port/rate fields vary in width across models, so generic code must branch on model before choosing a union view.
