# Research: sources/bpf-next/arch/arm64/include/uapi/asm/hwcap.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/hwcap.h`
Purpose: arm64 userspace CPU capability bit definitions for `AT_HWCAP`, `AT_HWCAP2`, and `AT_HWCAP3`.

Important symbols/configuration: long bit lists covering FP/SIMD, crypto, SVE/SME, MTE, BTI, RNG, F8, GCS, POE, LS64, etc., with 64-bit-safe `1UL` use for high bits.

Dependencies/integration: kernel populates auxv, libc and JITs consume these bits for feature dispatch.

Risks/study notes: pure UAPI ABI surface. High-bit usage and split across HWCAP/HWCAP2/HWCAP3 are important for forward compatibility and userspace probing logic.
