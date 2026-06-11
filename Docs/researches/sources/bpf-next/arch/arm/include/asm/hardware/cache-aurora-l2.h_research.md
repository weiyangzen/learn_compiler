# Research: sources/bpf-next/arch/arm/include/asm/hardware/cache-aurora-l2.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/cache-aurora-l2.h`
Purpose: register/bit definitions for Marvell Aurora shared L2 controller. Important content is register offsets for sync/range maintenance/error capture, policy/ECC/parity bits, and controller-identification constants like `AURORA_CACHE_ID`. Integration role is board/cache-controller driver support. Risks/study: this is pure MMIO ABI; correctness depends on matching hardware manuals.
