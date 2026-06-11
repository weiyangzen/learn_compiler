## `sources/bpf-next/tools/perf/arch/common.c`
**Purpose:** Cross-arch helper code for locating binutils and answering one architecture property. **Key symbols/config:** triplet lists for `arc/arm/arm64/powerpc/riscv32/riscv64/s390/sh/sparc/x86/mips`; `lookup_path()` scans `PATH`; `perf_env__lookup_binutils_path()` prefers native tool, then `CROSS_COMPILE`, then known triplets; `perf_env__lookup_objdump()` is the public wrapper; `perf_env__single_address_space()` returns false only for `"sparc"` because it directly returns `strcmp(...)`. **Dependencies/integration:** uses `perf_env__arch()`, `ui__error()`, `scnprintf()`, `zfree()`, and environment variables. **Risks/study notes:** exact arch-string matching is brittle; only `objdump` is exposed here; `single_address_space()` depends on C truthiness and is easy to misread because nonzero means true for all non-sparc arches.

## `sources/bpf-next/tools/perf/arch/common.h`
**Purpose:** Public declarations for the common arch helpers. **Key symbols/config:** forward-declares `struct perf_env`, exports `perf_env__lookup_objdump()` and `perf_env__single_address_space()`. **Dependencies/integration:** thin interface consumed by arch-aware perf code. **Risks/study notes:** no extra policy here; behavior lives entirely in `common.c`.

## `sources/bpf-next/tools/perf/arch/csky/include/perf_regs.h`
**Purpose:** C-SKY perf register ABI bridge. **Key symbols/config:** pulls UAPI register enum from `arch/csky/.../perf_regs.h`; defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and hardcodes `PERF_SAMPLE_REGS_ABI_32`. **Dependencies/integration:** used by unwind/sample code that needs perf’s register numbering and mask. **Risks/study notes:** ABI is fixed to 32-bit here, so any mixed-width support would need another layer.

## `sources/bpf-next/tools/perf/arch/loongarch/Makefile`
**Purpose:** Arch build knob. **Key symbols/config:** `PERF_HAVE_JITDUMP := 1`. **Dependencies/integration:** enables JIT dump support for LoongArch perf builds. **Risks/study notes:** no logic beyond feature advertisement.

## `sources/bpf-next/tools/perf/arch/loongarch/include/dwarf-regs-table.h`
**Purpose:** DWARF register-number to display-name table for LoongArch. **Key symbols/config:** `loongarch_regstr_tbl[]` exists only under `DEFINE_DWARF_REGSTR_TABLE`; maps 32 GPRs to `%r0`..`%r31`. **Dependencies/integration:** included by generic DWARF register-name code. **Risks/study notes:** only GPRs are listed; special registers are absent in this view.

## `sources/bpf-next/tools/perf/arch/loongarch/include/perf_regs.h`
**Purpose:** LoongArch perf register ABI bridge. **Key symbols/config:** imports UAPI enum; defines `PERF_REGS_MAX` and `PERF_REGS_MASK` from `PERF_REG_LOONGARCH_MAX`. **Dependencies/integration:** shared by unwinding and sample-register handling. **Risks/study notes:** unlike some other arches, no `PERF_SAMPLE_REGS_ABI` macro is defined here.

## `sources/bpf-next/tools/perf/arch/loongarch/util/header.c`
**Purpose:** Implements CPU ID extraction for LoongArch by parsing `/proc/cpuinfo`. **Key symbols/config:** `_get_field()` returns the last space-delimited token before newline; `_get_cpuid()` looks for `Model Name`; public APIs are `get_cpuid()` and `get_cpuid_str()`. **Dependencies/integration:** plugs into perf header/cpu identity reporting. **Risks/study notes:** parser is format-sensitive and only keeps the last token on the matched line; `get_cpuid()` checks `sz < strlen(cpuid)` instead of leaving room for NUL, so exact-fit buffers still truncate.

## `sources/bpf-next/tools/perf/arch/loongarch/util/unwind-libunwind.c`
**Purpose:** Maps libunwind LoongArch register IDs to perf’s internal register IDs. **Key symbols/config:** `libunwind__arch_reg_id()` handles `UNW_LOONGARCH64_R1..R31` and `UNW_LOONGARCH64_PC`, logging invalid IDs via `pr_err`. **Dependencies/integration:** connects libunwind stack unwinding to perf sample register storage. **Risks/study notes:** `R0` is intentionally absent from the mapping in this view; the trailing `return -EINVAL` is unreachable after the switch default.

## `sources/bpf-next/tools/perf/arch/mips/entry/syscalls/syscall_n64.tbl`
**Purpose:** ABI source table for MIPS N64 syscall numbering and entrypoints. **Key symbols/config:** four-column format `<nr> <abi> <name> <entry>`; large ordered mapping from `read` through newer syscalls like `io_uring`, `landlock`, `mseal`, `listns`, `rseq_slice_yield`. **Dependencies/integration:** build-time syscall metadata and ABI documentation input. **Risks/study notes:** numbering stability is critical; reserved gaps and `sys_ni_syscall` placeholders matter; one late row uses `common` ABI despite the header comment saying this file is always `n64`, which is worth validating when studying generation rules.

## `sources/bpf-next/tools/perf/arch/mips/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for MIPS. **Key symbols/config:** `mips_regstr_tbl[]` maps `$0..$31` plus `hi` and `lo` at DWARF slots 64 and 65 via `REG_DWARFNUM_NAME`. **Dependencies/integration:** included by generic DWARF naming code. **Risks/study notes:** register 29 is spelled `"%29"` instead of `"$29"` in the visible table, which looks like a likely typo.

## `sources/bpf-next/tools/perf/arch/mips/include/perf_regs.h`
**Purpose:** MIPS perf register ABI bridge. **Key symbols/config:** imports MIPS UAPI perf-reg definitions; sets `PERF_REGS_MAX` and `PERF_REGS_MASK`. **Dependencies/integration:** consumed by unwind and register-sampling code. **Risks/study notes:** no ABI-width macro is exposed here.

## `sources/bpf-next/tools/perf/arch/mips/util/unwind-libunwind.c`
**Purpose:** Translates libunwind MIPS register IDs into perf register IDs. **Key symbols/config:** `libunwind__arch_reg_id()` maps contiguous ranges `UNW_MIPS_R1..R25`, `R28..R31`, plus `UNW_MIPS_PC`; errors go to `pr_err`. **Dependencies/integration:** feeds perf’s unwind path. **Risks/study notes:** registers 26 and 27 are intentionally skipped in the mapping here; callers must tolerate `-EINVAL` for unsupported libunwind IDs.

## `sources/bpf-next/tools/perf/arch/parisc/entry/syscalls/syscall.tbl`
**Purpose:** PA-RISC syscall ABI table covering common, 32-bit, and 64-bit variants. **Key symbols/config:** five-column format allows compat entrypoints; many entries split time32/time64 behavior and arch wrappers such as `sys_clone_wrapper`, `parisc_*`, and `compat_sys_*`. **Dependencies/integration:** syscall-number source for build/ABI tooling. **Risks/study notes:** exact numbering plus compat dispatch are the main contracts; many “was ...” gaps and dual-width rows make accidental renumbering particularly dangerous.

## `sources/bpf-next/tools/perf/arch/powerpc/Makefile`
**Purpose:** Arch feature toggle. **Key symbols/config:** `PERF_HAVE_JITDUMP := 1`. **Dependencies/integration:** enables JIT dump support for PowerPC perf builds. **Risks/study notes:** configuration-only file.

## `sources/bpf-next/tools/perf/arch/powerpc/entry/syscalls/syscall.tbl`
**Purpose:** PowerPC syscall ABI table across `common`, `nospu`, `spu`, `32`, and `64` variants. **Key symbols/config:** extensive per-ABI dispatch, many compat entrypoints, late modern syscalls through `rseq_slice_yield`; includes PowerPC-specific wrappers such as `sys_ppc_*`, `sys_switch_endian`, `sys_rtas`. **Dependencies/integration:** build-time syscall metadata and ABI source. **Risks/study notes:** ABI diversity is the core complexity; consumers must preserve reserved slots and per-ABI meaning, especially around legacy 32-bit and SPU cases.

## `sources/bpf-next/tools/perf/arch/powerpc/include/arch-tests.h`
**Purpose:** Declares the PowerPC arch test-suite list. **Key symbols/config:** `extern struct test_suite *arch_tests[];`. **Dependencies/integration:** included by the local test registration code. **Risks/study notes:** minimal glue only.

## `sources/bpf-next/tools/perf/arch/powerpc/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for PowerPC. **Key symbols/config:** `powerpc_regstr_tbl[]` maps `%gpr0..%gpr31` and selected special registers (`msr`, `ctr`, `link`, `xer`, `dar`, `dsisr`) at specific DWARF numbers. **Dependencies/integration:** consumed by generic DWARF register printing. **Risks/study notes:** references ABI specs in comments; only a subset of special registers is named.

## `sources/bpf-next/tools/perf/arch/powerpc/include/perf_regs.h`
**Purpose:** PowerPC perf register ABI bridge plus test helper prototype. **Key symbols/config:** declares `perf_regs_load(u64 *regs)`; defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and `PERF_SAMPLE_REGS_ABI` chosen by `__powerpc64__`. **Dependencies/integration:** used heavily by unwind tests and libunwind integration. **Risks/study notes:** ABI width is compile-time, not runtime.

## `sources/bpf-next/tools/perf/arch/powerpc/tests/arch-tests.c`
**Purpose:** Registers PowerPC-specific perf tests. **Key symbols/config:** `arch_tests[]` currently exposes only `suite__dwarf_unwind` when `HAVE_DWARF_UNWIND_SUPPORT` is enabled. **Dependencies/integration:** test harness discovery table. **Risks/study notes:** very small surface; platform coverage depends on config.

## `sources/bpf-next/tools/perf/arch/powerpc/tests/dwarf-unwind.c`
**Purpose:** Builds a synthetic user-register and user-stack sample for PowerPC DWARF unwind tests. **Key symbols/config:** `sample_ustack()` copies up to 8 KiB from the stack pointer in `PERF_REG_POWERPC_R1`; `test__arch_unwind_sample()` allocates `PERF_REGS_MAX`, calls `perf_regs_load()`, and fills `regs_dump`. **Dependencies/integration:** depends on thread/maps APIs, `perf_regs_load`, and test harness types. **Risks/study notes:** unlike the x86 variant, this code does not `map__put(map)` after `maps__find()`, which may indicate a refcount leak depending on API semantics.

## `sources/bpf-next/tools/perf/arch/powerpc/tests/regs_load.S`
**Purpose:** Assembly helper that snapshots live PowerPC registers into a perf-formatted buffer. **Key symbols/config:** `perf_regs_load` stores GPR0-31 and selected control state (`NIP`, `LINK`, `XER`, `CTR`) using hard-coded offsets matching UAPI ptrace layout. **Dependencies/integration:** called by unwind tests. **Risks/study notes:** the “store NIP” path uses `mflr`, so the saved `NIP` is effectively the link register/call site rather than a true current instruction pointer; this is probably sufficient for tests but is worth remembering.

## `sources/bpf-next/tools/perf/arch/powerpc/util/auxtrace.c`
**Purpose:** Enables auxtrace recording for PowerPC `vpa_dtl` events. **Key symbols/config:** `auxtrace_record__init()` searches the evlist for an event name starting with `"vpa_dtl"`, moves it to the front, marks `needs_auxtrace_mmap`, allocates an `auxtrace_record`, and wires callbacks; `powerpc_vpadtl_recording_options()` forces `full_auxtrace` and default mmap sizes. **Dependencies/integration:** hooks into perf record/session auxtrace plumbing and uses `PERF_AUXTRACE_VPA_DTL`. **Risks/study notes:** matching is name-based rather than type/config-based; ordering of the auxtrace event is explicitly significant.

## `sources/bpf-next/tools/perf/arch/powerpc/util/evsel.c`
**Purpose:** PowerPC-specific sampling-weight policy. **Key symbols/config:** `arch_evsel__set_sample_weight()` sets `WEIGHT_STRUCT` via `evsel__set_sample_bit()`. **Dependencies/integration:** arch hook into evsel setup. **Risks/study notes:** behavior is intentionally tiny but changes sample payload shape.

## `sources/bpf-next/tools/perf/arch/powerpc/util/header.c`
**Purpose:** PowerPC CPU ID and metric runtime-parameter helpers. **Key symbols/config:** `is_compat_mode()` compares `AT_PLATFORM` vs `AT_BASE_PLATFORM`; `get_cpuid()` returns `"ver,rev"` from PVR using `mfspr(SPRN_PVR)`; `get_cpuid_str()` returns actual PVR or `0x00ffffff` in compatibility mode so JSON event selection falls back to `pmu-events/.../compat`; `arch_get_runtimeparam()` reads `/devices/hv_24x7/interface/{sockets|coresperchip}` based on metric aggregation mode. **Dependencies/integration:** uses `utils_header.h`, auxv, sysfs helpers, and metricgroup metadata. **Risks/study notes:** compat-mode policy is a deliberate abstraction, not raw hardware identity; string-based auxv comparison assumes both auxv values are valid strings.

## `sources/bpf-next/tools/perf/arch/powerpc/util/mem-events.c`
**Purpose:** Defines PowerPC memory-event aliases exposed through perf’s generic memory-event framework. **Key symbols/config:** `perf_mem_events_power[]` contains load/store templates for `"mem-loads"` and `"mem-stores"` using `%s/.../` formatting. **Dependencies/integration:** assigned into PMUs by `perf_pmu__arch_init()`. **Risks/study notes:** only two events are declared here; `ldlat` is false for both.

## `sources/bpf-next/tools/perf/arch/powerpc/util/mem-events.h`
**Purpose:** Header for the PowerPC memory-event table. **Key symbols/config:** extern declaration of `perf_mem_events_power[PERF_MEM_EVENTS__MAX]`. **Dependencies/integration:** shared between `mem-events.c` and `pmu.c`. **Risks/study notes:** no policy beyond symbol exposure.

## `sources/bpf-next/tools/perf/arch/powerpc/util/pmu.c`
**Purpose:** PowerPC PMU arch initialization. **Key symbols/config:** `perf_pmu__arch_init()` attaches `perf_mem_events_power` when `pmu->is_core` is true. **Dependencies/integration:** plugs memory-event alias tables into core PMUs only. **Risks/study notes:** non-core PMUs get no PowerPC mem-event mapping from this file.

## `sources/bpf-next/tools/perf/arch/powerpc/util/skip-callchain-idx.c`
**Purpose:** Post-processes PowerPC callchains to discard kernel-saved LR entries that are not semantically needed. **Key symbols/config:** `check_return_reg()` and `check_return_addr()` use libdwfl DWARF CFI (`.eh_frame` then `.debug_frame`) to decide whether the return address is on stack, still in LR, or LR plus a not-yet-used new frame; `arch_skip_callchain_idx()` returns slot `2`, `3`, or `-1`. **Dependencies/integration:** depends on thread/symbol/map resolution plus elfutils `Dwfl`/`Dwarf_Frame`; fixes duplicate arcs in call graphs. **Risks/study notes:** accuracy depends on available and correct unwind info; debug logging dereferences `al.sym->name` after symbol lookup and assumes a symbol was found when a DSO was found.

## `sources/bpf-next/tools/perf/arch/powerpc/util/sym-handling.c`
**Purpose:** PowerPC-specific symbol normalization and probe offset adjustment. **Key symbols/config:** `arch__choose_best_symbol()` rejects syscall alias names like `SyS*`/`compat_SyS*`; on non-ELFv2 builds, comparison/normalization helpers strip a leading dot; on ELFv2 builds, `arch__sym_update()` stores `st_other`, and `arch__fix_tev_from_maps()` / `arch__post_process_probe_trace_events()` adjust probe locations to local entry points using `PPC64_LOCAL_ENTRY_OFFSET`. **Dependencies/integration:** tied to symbol lookup, probe-event generation, and libelf-enabled symbol metadata. **Risks/study notes:** behavior is heavily ABI-dependent; the explicit `+8` KALLSYMS case is PowerPC-specific knowledge that matters for probe accuracy.

## `sources/bpf-next/tools/perf/arch/powerpc/util/unwind-libunwind.c`
**Purpose:** Maps libunwind PPC64 register IDs to perf register IDs. **Key symbols/config:** `libunwind__arch_reg_id()` handles GPR0-31 plus `LR`, `CTR`, `XER`, and `NIP`; invalid values log with `pr_err`. **Dependencies/integration:** bridge between libunwind and perf sample register numbering. **Risks/study notes:** this file is PPC64-specific in the visible mapping; trailing fallback `return -EINVAL` is redundant.

## `sources/bpf-next/tools/perf/arch/powerpc/util/utils_header.h`
**Purpose:** Low-level PowerPC header helpers around SPR access and PVR decoding. **Key symbols/config:** `mfspr(rn)` inline asm macro; `SPRN_PVR`, `PVR_VER`, `PVR_REV`. **Dependencies/integration:** used by PowerPC header/cpuid code. **Risks/study notes:** very arch-specific and assumes the toolchain supports the inline asm form.

## `sources/bpf-next/tools/perf/arch/riscv/Makefile`
**Purpose:** Arch feature toggle. **Key symbols/config:** `PERF_HAVE_JITDUMP := 1`. **Dependencies/integration:** enables JIT dump support for RISC-V perf builds. **Risks/study notes:** configuration-only.

## `sources/bpf-next/tools/perf/arch/riscv/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for RISC-V. **Key symbols/config:** `riscv_regstr_tbl[]` maps DWARF slots 0-31 to architectural names via `REG_DWARFNUM_NAME`. **Dependencies/integration:** included by generic DWARF naming code. **Risks/study notes:** the macro prepends `%` and the invocations already pass names like `"%zero"`, so the resulting strings look like `%%zero`, `%%ra`, etc.; that visible construction is worth verifying.

## `sources/bpf-next/tools/perf/arch/riscv/include/perf_regs.h`
**Purpose:** RISC-V perf register ABI bridge. **Key symbols/config:** imports UAPI perf register enum; defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, and `PERF_SAMPLE_REGS_ABI` from `__riscv_xlen` when available, else `PERF_SAMPLE_REGS_NONE`. **Dependencies/integration:** shared by unwind/sample code. **Risks/study notes:** compile-time ABI detection means cross-build environments must define `__riscv_xlen` correctly.

## `sources/bpf-next/tools/perf/arch/riscv/util/header.c`
**Purpose:** Implements RISC-V CPU ID parsing from `/proc/cpuinfo`. **Key symbols/config:** `_get_cpuid()` collects `mvendorid`, `marchid`, and `mimpid`, then formats `mvendorid-marchid-mimpid`; public entrypoints are `get_cpuid()` and `get_cpuid_str()`. **Dependencies/integration:** plugs into perf header CPU identification. **Risks/study notes:** `get_cpuid()` dereferences `cpuid` with `strlen(cpuid)` without first checking for NULL; the size check also appears off-by-one for the trailing NUL.

## `sources/bpf-next/tools/perf/arch/s390/Makefile`
**Purpose:** Arch feature toggle. **Key symbols/config:** `PERF_HAVE_JITDUMP := 1`. **Dependencies/integration:** enables JIT dump support for s390 perf builds. **Risks/study notes:** configuration-only.

## `sources/bpf-next/tools/perf/arch/s390/entry/syscalls/syscall.tbl`
**Purpose:** s390 syscall ABI table. **Key symbols/config:** simple `<nr> <abi> <syscall> <entry>` format with `common` ABI only; tracks legacy, modern, and arch-specific syscalls such as `s390_runtime_instr`, `s390_pci_mmio_*`, `s390_guarded_storage`. **Dependencies/integration:** build-time syscall-number source and ABI documentation input. **Risks/study notes:** stable numbering is the contract; unlike mixed-ABI tables, complexity is mostly in reserved holes and s390-only entries.

## `sources/bpf-next/tools/perf/arch/s390/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for s390 plus a reusable alias. **Key symbols/config:** `s390_dwarf_regs[]` names GPRs, FP regs, control regs, access regs, and PSW pieces; under `DEFINE_DWARF_REGSTR_TABLE`, `s390_regstr_tbl` aliases that array. **Dependencies/integration:** used by generic DWARF naming code. **Risks/study notes:** unlike some other arch headers, the base array is always defined under the header guard, not only under the table macro.

## `sources/bpf-next/tools/perf/arch/s390/include/perf_regs.h`
**Purpose:** s390 perf register ABI bridge plus register-load helper declaration. **Key symbols/config:** declares `perf_regs_load(u64 *regs)` and defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, `PERF_SAMPLE_REGS_ABI_64`. **Dependencies/integration:** used by unwind tests and sample-register handling. **Risks/study notes:** no SPDX tag is present in this snippet, unlike neighboring files.

## `sources/bpf-next/tools/perf/arch/s390/util/auxtrace.c`
**Purpose:** Auxtrace support for s390 CPU Measurement Sampling Facility diagnose mode. **Key symbols/config:** looks for an event with `attr.config == PERF_EVENT_CPUM_SF_DIAG`; `cpumsf_recording_options()` forces `full_auxtrace` and sizes AUX pages based on requested frequency; `auxtrace_info->type = PERF_AUXTRACE_S390_CPUMSF`. **Dependencies/integration:** hooks into perf record/session auxtrace plumbing and `evlist` iteration. **Risks/study notes:** only diagnose mode triggers auxtrace here; sizing heuristics assume default frequency-to-buffer scaling.

## `sources/bpf-next/tools/perf/arch/s390/util/header.c`
**Purpose:** Builds an s390 CPU ID string from `/proc/sysinfo` and optionally `/proc/service_levels`. **Key symbols/config:** `get_cpuid()` extracts `Manufacturer`, `Type`, `Model`, and optionally CPU-MF `version` and `authorization`, returning comma-separated output; `get_cpuid_str()` allocates a 128-byte buffer and reuses `get_cpuid()`. **Dependencies/integration:** used by perf header CPU identification. **Risks/study notes:** parser is line-format sensitive but intentionally tolerant of missing `/proc/service_levels`; it returns `ENOBUFS` when the final `snprintf` length exceeds the caller buffer.

## `sources/bpf-next/tools/perf/arch/s390/util/machine.c`
**Purpose:** Adjusts kernel module text start/size for s390 symbol handling. **Key symbols/config:** `arch__fix_module_text_start()` reads `module/<name>/sections/.text`, where `name` is expected in bracketed form, and shrinks module size by the offset between module load address and text segment start. **Dependencies/integration:** uses sysfs helpers and perf symbol/debug plumbing. **Risks/study notes:** assumes the incoming name format matches `/proc/modules` style; adjustment logic is specifically about GOT-at-start layout.

## `sources/bpf-next/tools/perf/arch/s390/util/pmu.c`
**Purpose:** s390 PMU arch initialization. **Key symbols/config:** marks PMUs named `pai_crypto`, `pai_ext`, or `cpum_cf` as `selectable`. **Dependencies/integration:** plugs into generic `perf_pmu__arch_init()` flow. **Risks/study notes:** name-based policy means exact PMU naming matters.

## `sources/bpf-next/tools/perf/arch/sh/entry/syscalls/syscall.tbl`
**Purpose:** SuperH syscall ABI table. **Key symbols/config:** `common`-only format, mixes legacy 16-bit UID/GID entrypoints, time32/time64 transitions, and newer syscalls through `rseq_slice_yield`. **Dependencies/integration:** ABI/build source for syscall numbering and entrypoint mapping. **Risks/study notes:** stable numbering and compatibility placeholders are the important contracts; several reserved slots are preserved verbatim.

## `sources/bpf-next/tools/perf/arch/sh/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for SuperH. **Key symbols/config:** `sh_regstr_tbl[]` names `r0..r15`, `pc`, and `pr`. **Dependencies/integration:** included by generic DWARF naming code. **Risks/study notes:** compact table; no extra special registers beyond `pc/pr` in this view.

## `sources/bpf-next/tools/perf/arch/sparc/Makefile`
**Purpose:** Arch feature toggle. **Key symbols/config:** `PERF_HAVE_JITDUMP := 1`. **Dependencies/integration:** enables JIT dump support for SPARC perf builds. **Risks/study notes:** configuration-only.

## `sources/bpf-next/tools/perf/arch/sparc/entry/syscalls/syscall.tbl`
**Purpose:** SPARC syscall ABI table across `common`, `32`, and `64` entries. **Key symbols/config:** mixes classic SunOS/compat cases, SPARC-specific wrappers, and newer syscalls through `rseq_slice_yield`; comments track reserved or repurposed slots. **Dependencies/integration:** syscall-number/entrypoint source for build and ABI tooling. **Risks/study notes:** high compat complexity; note the interplay between 32-bit compat entrypoints and 64-bit native handlers.

## `sources/bpf-next/tools/perf/arch/sparc/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name table for SPARC. **Key symbols/config:** `sparc_regstr_tbl[]` names global/output/local/input registers and a full `%f0..%f63` FP set. **Dependencies/integration:** used by generic DWARF register-name code. **Risks/study notes:** this table is broader than many others because it includes a large FP register bank.

## `sources/bpf-next/tools/perf/arch/x86/Makefile`
**Purpose:** Arch feature toggle. **Key symbols/config:** `PERF_HAVE_JITDUMP := 1`. **Dependencies/integration:** enables JIT dump support for x86 perf builds. **Risks/study notes:** configuration-only.

## `sources/bpf-next/tools/perf/arch/x86/entry/syscalls/syscall_32.tbl`
**Purpose:** i386 syscall ABI table. **Key symbols/config:** five-column format with optional compat entrypoint and `noreturn`; spans classic i386 syscalls, compat wrappers, and modern additions through `rseq_slice_yield`. **Dependencies/integration:** build-time source of 32-bit syscall numbers/stubs. **Risks/study notes:** table encodes many legacy oddities (`break`, `stty`, `gtty`, obsolete holes) that consumers must preserve for ABI stability.

## `sources/bpf-next/tools/perf/arch/x86/entry/syscalls/syscall_64.tbl`
**Purpose:** x86_64 and x32 syscall ABI table. **Key symbols/config:** `common/64/x32` ABI columns; native syscall numbering through `rseq_slice_yield`; explicit note that numbers `512-547` are the legacy x32-special range, with new calls added after the last common entry. **Dependencies/integration:** build-time source for 64-bit/x32 syscall stubs and metadata. **Risks/study notes:** x32 numbering is the key special case; comments are part of the contract because they explain why later numbering avoids `387-423` and `512-547`.

## `sources/bpf-next/tools/perf/arch/x86/include/arch-tests.h`
**Purpose:** Declares x86-specific tests and the arch test-suite list. **Key symbols/config:** prototypes for `rdpmc`, optional instruction-decoder tests, Intel PT tests, breakpoint-modify, AMD IBS tests, hybrid parsing tests, and `DECLARE_SUITE(x86_topdown)`; exports `arch_tests[]`. **Dependencies/integration:** central header for x86 perf test registration. **Risks/study notes:** build-time feature guards (`HAVE_EXTRA_TESTS`) shape which tests exist.

## `sources/bpf-next/tools/perf/arch/x86/include/dwarf-regs-table.h`
**Purpose:** DWARF register-name tables for x86 32-bit and 64-bit. **Key symbols/config:** `x86_32_regstr_tbl[]` names eight GPRs, with `$stack` instead of `%sp`; `x86_64_regstr_tbl[]` names `%ax/%dx/.../%r15`. **Dependencies/integration:** included by generic DWARF register-name code. **Risks/study notes:** deliberately presentation-oriented names, not exact raw architectural register spellings.

## `sources/bpf-next/tools/perf/arch/x86/include/perf_regs.h`
**Purpose:** x86 perf register ABI bridge plus register-load helper declaration. **Key symbols/config:** declares `perf_regs_load(u64 *regs)`; `PERF_REGS_MAX` is `PERF_REG_X86_XMM_MAX`; 32-bit builds use `PERF_REG_X86_32_MAX`, 64-bit builds mask out `DS/ES/FS/GS` via `REG_NOSUPPORT` and use `PERF_SAMPLE_REGS_ABI_64`. **Dependencies/integration:** shared by unwind tests and sample-register code. **Risks/study notes:** max register index includes XMM, but the 64-bit sample mask only covers through `PERF_REG_X86_64_MAX`, so SIMD regs are not sampled by this mask.

## `sources/bpf-next/tools/perf/arch/x86/tests/amd-ibs-period.c`
**Purpose:** Large hardware-backed regression test suite for AMD IBS sample-period handling. **Key symbols/config:** exercises `ibs_fetch` and `ibs_op` PMUs using real `perf_event_open`, mmap ring buffers, and `ioctl(PERF_EVENT_IOC_PERIOD)`; key helpers are `dummy_workload_1/2`, ring-buffer readers, config/period/ioctl test tables, `ibs_*_test()` families, `get_perf_event_max_sample_rate()`, and `kernel_v6_15_or_newer()`. **Dependencies/integration:** depends on x86 AMD hardware, PMU discovery, `/proc/sys/kernel/perf_event_max_sample_rate`, `perf bench`, and the perf test harness; registered as an exclusive test. **Risks/study notes:** highly environment-sensitive and potentially slow/flaky; several result tables are mutated at runtime based on max sample rate; `kernel_v6_15_or_newer()` is visibly wrong for kernels like `7.x` because it requires `major >= 6 && minor >= 15` rather than proper lexicographic version comparison.

## `sources/bpf-next/tools/perf/arch/x86/tests/amd-ibs-via-core-pmu.c`
**Purpose:** Verifies which precise events can be opened through the AMD IBS-op core PMU path. **Key symbols/config:** static `sub_tests[]` enumerate hardware/raw configs and expected validity; `event_open()` always requests `precise_ip = 1`; `test__amd_ibs_via_core_pmu()` checks open success/failure against expectations. **Dependencies/integration:** requires `ibs_op` PMU presence and real `perf_event_open` support. **Risks/study notes:** pure capability test, so failures may reflect kernel/PMU behavior rather than parser bugs.

## `sources/bpf-next/tools/perf/arch/x86/tests/arch-tests.c`
**Purpose:** Registers x86 test suites. **Key symbols/config:** defines Intel PT and hybrid suites, optional instruction-decoder suite, x86_64-only breakpoint-modify suite, AMD IBS suites, and `suite__x86_topdown`; `arch_tests[]` orders them for discovery. **Dependencies/integration:** central x86 hookup into the perf test harness. **Risks/study notes:** suite presence depends on compile-time feature guards and architecture macros.

## `sources/bpf-next/tools/perf/arch/x86/tests/bp-modify.c`
**Purpose:** Tests ptrace-driven hardware breakpoint modification behavior on x86_64. **Key symbols/config:** `spawn_child()` creates a tracee that stops before calling `bp_1`; `bp_modify1()` sets DR0 to `bp_2`, rewrites it to `bp_1`, then confirms RIP stops at `bp_1`; `bp_modify2()` verifies that rewriting DR0 to `-1` fails and the original breakpoint still fires. **Dependencies/integration:** uses ptrace `PTRACE_POKEUSER/PEEKUSER/CONT/DETACH`, debug register layout, and the test harness. **Risks/study notes:** architecture-specific to x86 debug regs and assumes ptrace permissions plus stable user struct layout.

## `sources/bpf-next/tools/perf/arch/x86/tests/dwarf-unwind.c`
**Purpose:** Builds a synthetic x86 user-register and user-stack sample for DWARF unwinding tests. **Key symbols/config:** `sample_ustack()` copies up to 8 KiB from `PERF_REG_X86_SP`, looks up the containing map, and unpoisons copied data under `MEMORY_SANITIZER`; `test__arch_unwind_sample()` allocates/fills `regs_dump` using `perf_regs_load()`. **Dependencies/integration:** depends on thread/maps APIs, `perf_regs_load`, and the test harness. **Risks/study notes:** unlike the PowerPC variant, this one explicitly `map__put(map)`, which suggests ownership discipline matters here.

## `sources/bpf-next/tools/perf/arch/x86/tests/gen-insn-x86-dat.awk`
**Purpose:** Converts `objdump -dSw` output into C test vectors for the x86 instruction-decoder test. **Key symbols/config:** toggles collection between `Start here` / `Stop here`; parses disassembly lines into byte arrays plus expected opcode/branch/relative metadata from `Expecting:` comments; emits initializer records for inclusion by `insn-x86.c`. **Dependencies/integration:** invoked by the companion shell script and depends on objdump output shape. **Risks/study notes:** parser is format-fragile by design; any objdump layout drift can break generation.

## `sources/bpf-next/tools/perf/arch/x86/tests/gen-insn-x86-dat.sh`
**Purpose:** Regenerates 32-bit and 64-bit x86 instruction-decoder test data. **Key symbols/config:** requires `uname -m == x86_64`; compiles `insn-x86-dat-src.c` with `gcc` (native and `-m32`), runs `objdump -dSw | awk -f gen-insn-x86-dat.awk`, writes `insn-x86-dat-{64,32}.c`, and warns via trap if binutils may be too old. **Dependencies/integration:** build-time maintenance script for the x86 decoder tests. **Risks/study notes:** requires 32-bit toolchain support and objdump behavior compatible with the AWK parser.

## `sources/bpf-next/tools/perf/arch/x86/tests/hybrid.c`
**Purpose:** Parser/attribute regression tests for x86 hybrid PMU event syntax. **Key symbols/config:** many `test__hybrid_*` helpers validate parsed `evlist/evsel` attributes for hardware, raw, cache, group, modifier, and PMU-specific event strings; `test__hybrid_events[]` is the case table; `test_event()` runs `parse_events()` and checks results; `test__hybrid()` skips when only one core PMU exists. **Dependencies/integration:** depends on event parser, PMU discovery, parse error reporting, and perf test harness. **Risks/study notes:** this is parser semantics coverage, not hardware counting coverage; good study entry if you need to understand how hybrid PMU names are encoded into `type/config/config1/config2`.
