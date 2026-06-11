# Research: sources/bpf-next/tools/memory-model/linux-kernel.def

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/memory-model/linux-kernel.def`
Purpose: macro-to-memory-model mapping layer defining how Linux synchronization primitives are interpreted by the LKMM tools. Important symbols: macro rewrites for `READ_ONCE`/`WRITE_ONCE`, barriers (`smp_mb`, `smp_rmb`, `barrier`), locking, RCU/SRCU, atomics, exchanges, and acquire/release variants, all mapped onto abstract actions like `__load{}`, `__store{}`, `__fence{}`, `__atomic_op_return{}`. Dependencies/integration: feeds Herd/LKMM model evaluation together with the `.cat` rules; it is effectively the executable specification boundary between C-like litmus syntax and the formal model. Risks/study notes: semantic accuracy here is critical because many higher-level primitives are just aliases over the abstract actions; this file is the best place to study API-level memory-order intent.
