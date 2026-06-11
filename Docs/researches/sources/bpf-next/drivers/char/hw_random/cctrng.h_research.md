# Research: sources/bpf-next/drivers/char/hw_random/cctrng.h

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/cctrng.h`
- Purpose: Local register/bitfield definition header for the CryptoCell TRNG driver.
- Important symbols/configuration: entropy quality constant `CC_TRNG_QUALITY`, ROSC count, EHR size, host/RNG IRQ masks, register offsets for RNG, host RGF, and NVM blocks.
- Dependencies: Used only by `cctrng.c`; relies on `BITS_PER_TYPE(u32)` from kernel bitops headers.
- Integration role: Encodes the hardware ABI that `cctrng.c` programs and interprets.
- Risks: Bit-shift/size constants must stay aligned with the hardware manual; several masks are built indirectly via macros in the `.c` file, so off-by-one errors here would propagate widely.
- Study notes: `CC_HOST_RNG_IRQ_MASK` is derived from the host IRR shift constant, not a hardcoded literal.
