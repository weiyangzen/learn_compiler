# Research: sources/binutils-gdb/gprofng/common/cpuid.c

Source group: `group-000455-1f0e3777e712`
Grouped report: `Docs/researches/groups/group-000455-1f0e3777e712_research.md`

## `sources/binutils-gdb/gprofng/common/cpuid.c`

- Purpose: cross-architecture CPU identification helper used to cache vendor/family/model data for later feature selection.
- Important symbols/config: `cpuid_regs_t` stores raw register results; `cpuid_info_t` caches parsed vendor/model/family/max-eax/vendor string. On x86, `my_cpuid()` wraps GCC’s `__get_cpuid()`, and macros like `CPI_FAMILY`, `CPI_MODEL_XTD`, and `IS_EXTENDED_MODEL_INTEL()` decode leaf `1`. `get_cpuid_info()` is the central lazy initializer; `cpuid_getvendor()`, `cpuid_getfamily()`, and `cpuid_getmodel()` are inline accessors.
- Dependencies: x86 uses `<cpuid.h>`. AArch64 reads `MIDR_EL1` with inline asm and maps implementer IDs to `AARCH64_VENDORSTR_ARM`/`ARM_CPU_IMP_*`. RISC-V optionally uses `riscv_hwprobe`/`__NR_riscv_hwprobe`. Debug logging depends on `Tprintf`/`TprintfT` macros and type aliases like `uint_t`.
- Integration role: this file abstracts enough CPU identity for `core_pcbe.c` and related hardware-counter code to select event tables and present implementation names without each caller handling architecture-specific probing.
- Risks and study notes: the cache is process-global and unsynchronized; it is simple but assumes one-time initialization is race-tolerant. The AMD extended-model branch appears suspicious: it applies `CPI_FAMILY()` to `cpi->cpi_family` after that field has already been reduced to a family number, which can mis-handle AMD’s “base family 0xF” rule. The AArch64 path only populates vendor/model, not a richer feature set. The RISC-V branch is conditional and weakly populated, falling back to zeros when hwprobe support is absent.
