# Research: sources/bpf-next/arch/s390/include/asm/airq.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/airq.h`
Purpose/role: public interface for adapter interrupts and adapter interrupt vectors. Important pieces are `struct airq_struct`, `struct airq_iv`, registration helpers, vector allocation/free/scan, and per-bit lock/data/pointer accessors.

Dependencies/integration: ties into interrupt subclass handling (`isc`), DMA-backed summary/vector storage, and bit-spinlocks. Risks/study notes: the bitlock helpers xor the bit index with `BITS_PER_LONG - 1` to compensate for s390 bit ordering, and optional `AIRQ_IV_*` feature flags determine which side arrays actually exist.
