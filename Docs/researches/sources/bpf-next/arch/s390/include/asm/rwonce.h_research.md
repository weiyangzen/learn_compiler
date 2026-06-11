# Research: sources/bpf-next/arch/s390/include/asm/rwonce.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/rwonce.h`
Adds an s390-specific `READ_ONCE_ALIGNED_128(x)` using `lpq` for aligned 128-bit concurrent loads, then falls back to `asm-generic/rwonce.h` for the rest. The macro hard-fails size mismatches with `BUILD_BUG_ON` and documents a specification exception risk on misalignment, so alignment is part of the ABI contract.
