# Research: sources/binutils-gdb/bfd/pc532-mach.c

Source group: `group-000143-dabacf36dca3`
Grouped report: `Docs/researches/groups/group-000143-dabacf36dca3_research.md`

## `sources/binutils-gdb/bfd/pc532-mach.c`
Purpose: Concrete a.out backend for Mach3/532 binaries on ns32k, split from older monolithic code to support multiple formats.

Important symbols/configuration:
- Mach/a.out layout overrides: `N_HEADER_IN_TEXT(x)`, `N_TXTSIZE(x)`, custom `N_TXTADDR(x)`.
- Addressing/page config: `TEXT_START_ADDR 0x10000`, `TARGET_PAGE_SIZE 0x1000`, `SEGMENT_SIZE`.
- Target identity: `DEFAULT_ARCH bfd_arch_ns32k`, `TARGETNAME "a.out-pc532-mach"`.
- Writer: `MY(write_object_contents)` sets machine type and flags then emits headers.

Dependencies:
- Generic a.out support via `libaout.h`, `aout/aout64.h`, and `aout-target.h`.
- ns32k reloc type lookup function.

Integration role:
- Encodes Mach3/532-specific executable header/address semantics via macros before including `aout-target.h`.
- `MY(write_object_contents)` selects `M_NS32032` vs `M_NS32532` based on `bfd_get_mach`, sets backend exec flags, and writes headers.

Risks:
- The custom `N_TXTADDR` logic is format-specific and easy to break if reused casually.
- Duplicate `#define SEGMENT_SIZE TARGET_PAGE_SIZE` appears harmless but hints at legacy macro layering.
- Like other macro-template backends, most fragility is configuration-level rather than algorithmic.

Study notes:
- Compare with `ns32knetbsd.c`: both are thin wrappers, but this one includes more target-specific loader/address policy.
- The comments explain why standard a.out header/text assumptions do not fit this target.
