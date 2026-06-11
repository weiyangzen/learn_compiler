## `sources/bpf-next/tools/objtool/include/objtool/check.h`
- Purpose: central objtool instruction-analysis interface; defines per-instruction/state data used by CFG, CFI, alternatives, and disassembly paths.
- Important symbols: `struct insn_state` carries CFI plus uaccess/DF/noinstr flags; `struct alt_group` flattens alternative-instruction CFI by byte offset; `struct instruction` is the core decoded-insn record with relocation/call/jump/alt metadata and many analysis flags.
- Dependencies: pulls in `objtool/cfi.h`, `objtool/arch.h`; uses ELF symbol/section/reloc types via forward references; depends on kernel list/hash primitives.
- Integration role: consumed by check/ORC/trace/disassembly code; helper inlines such as `is_jump()`, `insn_call_dest()`, iteration macros, and `insn_func()` normalize common analysis decisions.
- Risks/study notes: bitfields in `struct instruction` are dense and stateful; `alt_group->cfi` sharing means alternative handling depends on correct lifetime/aliasing; `insn_call_dest()` deliberately suppresses dynamic call/jump destinations.

## `sources/bpf-next/tools/objtool/include/objtool/checksum.h`
- Purpose: conditional checksum helpers for livepatch builds.
- Important symbols: `checksum_init/update/finish()` are real only under `BUILD_KLP`; otherwise they compile to no-ops.
- Dependencies: includes `objtool/elf.h`; under `BUILD_KLP` expects XXH3 APIs and `dbg_checksum()`.
- Integration role: lets generic objtool code record per-function content digests only when livepatch diffing needs them.
- Risks/study notes: `checksum_finish()` stores digest and nulls the state pointer but does not free it here, so ownership is external; no-op stubs keep non-KLP builds link-clean.

## `sources/bpf-next/tools/objtool/include/objtool/checksum_types.h`
- Purpose: type definitions for stored symbol checksums and optional XXH3 runtime state.
- Important symbols: `struct sym_checksum { addr, checksum }`; `struct checksum` is either `{ XXH3_state_t *state; XXH64_hash_t checksum; }` or empty.
- Dependencies: `u64`-sized fields assumed from kernel types; `xxhash.h` only with `BUILD_KLP`.
- Integration role: embedded into `struct symbol` so checksum-aware and checksum-free builds share a common symbol layout API.
- Risks/study notes: empty `struct checksum {}` in non-KLP builds is a portability-sensitive GNU extension assumption.

## `sources/bpf-next/tools/objtool/include/objtool/disas.h`
- Purpose: disassembly abstraction with compile-time opt-in via `DISAS`.
- Important symbols: context lifecycle (`disas_context_create/destroy`), instruction rendering (`disas_insn`, `disas_result`, `disas_print_*`), and alternative naming helpers.
- Dependencies: when `DISAS` is off, includes `objtool/warn.h` and returns stubs, with a rebuild warning on context creation.
- Integration role: lets tracing/warnings print symbolic instruction context without hard-linking libopcodes in minimal builds.
- Risks/study notes: callers must tolerate `NULL`/`-1` stubs when disassembly support is absent.

## `sources/bpf-next/tools/objtool/include/objtool/elf.h`
- Purpose: objtool’s in-memory ELF model plus creation/query/mutation helpers.
- Important symbols: `struct section`, `struct symbol`, `struct reloc`, `struct elf`; creation APIs for sections/symbols/relocs; lookup APIs; many inline classifiers and relocation accessors.
- Dependencies: `gelf.h`, kernel list/hash/rbtree/jhash helpers, `objtool/endianness.h`, `arch/elf.h`, checksum types.
- Integration role: foundational layer for objtool reads/writes, symbol correlation, relocation rewriting, ORC emission, livepatch post-processing.
- Risks/study notes: relocation helpers assume RELA-shaped access in several places; `mark_sec_changed()` mutates both section and owning ELF dirty bits; `_sym_next_reloc` packs a pointer plus jump-table tag bit, so pointer alignment assumptions matter.

## `sources/bpf-next/tools/objtool/include/objtool/endianness.h`
- Purpose: endian-conversion helpers for reading/writing target-native ELF data on possibly different-endian hosts.
- Important symbols: `need_bswap()` and `__bswap_if_needed(ehdr, val)`.
- Dependencies: `linux/kernel.h`, system `<endian.h>`, `GElf_Ehdr`.
- Integration role: used by ELF accessors such as `annotype()` to interpret raw section payloads correctly.
- Risks/study notes: macro only supports 2/4/8-byte values; anything else triggers `BUILD_BUG()`.

## `sources/bpf-next/tools/objtool/include/objtool/klp.h`
- Purpose: livepatch-specific constants, section names, and command entrypoints.
- Important symbols: `SHF_RELA_LIVEPATCH`, `SHN_LIVEPATCH`, `KLP_*_SEC` names, `struct klp_reloc`, `cmd_klp_diff()`, `cmd_klp_post_link()`.
- Dependencies: kernel livepatch ABI conventions.
- Integration role: shared contract between diff/post-link stages and emitted intermediate/final ELF layout.
- Risks/study notes: section-name constants are effectively ABI; changes would break toolchain stage handoff.

## `sources/bpf-next/tools/objtool/include/objtool/objtool.h`
- Purpose: top-level objtool file/session state and public command entrypoints.
- Important symbols: `struct objtool_file` wraps the loaded ELF plus instruction hash/lists and options-derived flags; `struct pv_state` tracks paravirt targets.
- Dependencies: kernel hash/list helpers, `objtool/elf.h`.
- Integration role: shared state object passed into check/ORC/paravirt code; `objtool_open_read()` and `objtool_pv_add()` are declared here.
- Risks/study notes: `objtool_file` mixes persistent object data with one-run analysis lists, so reuse across multiple inputs is intentionally blocked in `objtool.c`.

## `sources/bpf-next/tools/objtool/include/objtool/orc.h`
- Purpose: ORC unwind generation/dump API.
- Important symbols: `init_orc_entry()`, `orc_print_dump()`, `write_orc_entry()`.
- Dependencies: includes `objtool/check.h` for `instruction`/CFI types.
- Integration role: bridges instruction/CFI analysis to final `.orc_unwind` section emission and dump formatting.
- Risks/study notes: API assumes the architecture-specific `struct orc_entry` layout from included asm headers elsewhere.

## `sources/bpf-next/tools/objtool/include/objtool/special.h`
- Purpose: abstraction for runtime-patchable “special” sections such as alternatives, jump tables, and exception tables.
- Important symbols: `struct special_alt`, `special_get_alts()`, arch hooks for alternative relocation/switch-table/feature naming.
- Dependencies: `objtool/check.h`, `objtool/elf.h`, arch-specific support.
- Integration role: parsed special-section metadata feeds analysis and livepatch extraction logic.
- Risks/study notes: `key_addend` is `u8`, so consumers rely on compact encoded addends for jump-label keys.

## `sources/bpf-next/tools/objtool/include/objtool/trace.h`
- Purpose: trace-printing macros for instruction/alternative/state debugging, enabled only with `DISAS`.
- Important symbols: `TRACE_*` macro family, global `trace`/`trace_depth`, `trace_insn_state()`, `trace_alt_begin/end()`.
- Dependencies: `objtool/check.h`, `objtool/disas.h`; falls back to empty macros when `DISAS` is off.
- Integration role: lightweight instrumentation layer around analysis walks without forcing runtime checks at every call site.
- Risks/study notes: some macros mutate `insn->trace`; depth accounting must stay balanced across alternative-entry/exit paths.

## `sources/bpf-next/tools/objtool/include/objtool/util.h`
- Purpose: tiny utility macro wrapper for checked `snprintf`.
- Important symbols: `snprintf_check()`.
- Dependencies: `objtool/warn.h`.
- Integration role: standardizes truncation/error handling in symbol/section name construction.
- Risks/study notes: macro treats truncation as fatal-style error reporting, not silent clipping.

## `sources/bpf-next/tools/objtool/include/objtool/warn.h`
- Purpose: warning/error/debug formatting helpers tied to objtool symbols/sections/instructions.
- Important symbols: `offstr()`, `WARN_*`, `ERROR_*`, `BT_INSN`, debug indentation macros, `dbg_checksum()`.
- Dependencies: libc, `objtool/builtin.h`, `objtool/elf.h`; uses global `opts`, `objname`, and disassembly helpers.
- Integration role: central diagnostics layer used across objtool sources, including backtrace/disassembly output.
- Risks/study notes: `offstr()` allocates; callers/macros free internally. `WARN_INSN` suppresses repeated warnings by setting `sym->warned`.

## `sources/bpf-next/tools/objtool/klp-diff.c`
- Purpose: livepatch diff engine that compares original vs patched objects and emits a patch object containing changed code, dependencies, and intermediate KLP metadata.
- Important symbols/config: symbol correlation (`correlate_symbols()`), checksum loading (`read_sym_checksums()`), change marking (`mark_changed_functions()`), cloning (`clone_symbol()`, `clone_reloc()`, `clone_special_sections()`), KLP metadata emission (`create_klp_sections()`), fake special-entry symbols (`create_fake_symbols()`).
- Dependencies: objtool ELF/warn/util/arch/livepatch headers, kernel livepatch external structs, `Module.symvers`, object checksum sections, relocation helpers.
- Integration role: first stage in livepatch module generation pipeline; rewrites needed references as regular or KLP relocations and emits `.init.klp_*`, `__klp_relocs`, copied imports, and only selected special-section entries.
- Risks/study notes: symbol correlation is heuristic-heavy (`demangled_name`, FILE symbol ordering, duplicate `sympos` hacks for `vmlinux.o`); relocation conversion mutates patched ELF relocation symbols in-place during processing; special-section handling depends on annotations/entsize/reloc patterns and will fail hard when metadata is missing.

## `sources/bpf-next/tools/objtool/klp-post-link.c`
- Purpose: final livepatch post-link fixer that converts intermediate `__klp_relocs` entries into real livepatch relocation sections and marks placeholder symbols/relocs appropriately.
- Important symbols: `fix_klp_relocs()`, `cmd_klp_post_link()`.
- Dependencies: objtool ELF/warn/util/livepatch headers, `gelf_update_sym`, `linux/livepatch_external.h`.
- Integration role: last pipeline stage after module link; creates `.klp.rela.*` sections with `SHF_RELA_LIVEPATCH`, updates KLP symbols to `SHN_LIVEPATCH`, and disables original fallback relocs by zeroing reloc type.
- Risks/study notes: assumes strict intermediate symbol name format `.klp.sym.mod.sym,pos`; malformed `__klp_relocs` is fatal; it mutates live symbols and base-section relocations in place.

## `sources/bpf-next/tools/objtool/noreturns.h`
- Purpose: sorted manifest of kernel functions objtool must treat as non-returning.
- Important symbols: repeated `NORETURN(name)` entries.
- Dependencies: consumer defines `NORETURN`.
- Integration role: supplements CFG reconstruction where ELF/debug metadata alone is insufficient.
- Risks/study notes: list staleness directly affects unreachable-path analysis; sortedness is documented and likely assumed for maintenance.

## `sources/bpf-next/tools/objtool/objtool.c`
- Purpose: main entrypoint and minimal session bootstrap for objtool.
- Important symbols: singleton `static struct objtool_file file`, `objtool_open_read()`, `objtool_pv_add()`, `top_level_dir()`, `main()`.
- Dependencies: subcmd exec/pager, objtool builtin/warn interfaces, ELF loader.
- Integration role: enforces one-open-file-at-a-time model, initializes per-file lists/hashes, routes `objtool klp ...` vs generic builtin dispatch, and installs signal handling.
- Risks/study notes: singleton `file` makes the process intentionally non-reentrant for multiple simultaneous objects; `top_level_dir()` infers kernel-tree root from `/proc/self/exe` layout.

## `sources/bpf-next/tools/objtool/orc_dump.c`
- Purpose: standalone dumper for existing `.orc_unwind` metadata.
- Important symbols: `orc_dump()`.
- Dependencies: raw libelf/GElf APIs, asm ORC types, objtool ORC printer.
- Integration role: reads `.orc_unwind`, `.orc_unwind_ip`, optional `.rela.orc_unwind_ip`, and prints each ORC entry with either symbol+addend or direct IP.
- Risks/study notes: tolerant of missing ORC sections by returning 0; mixes raw libelf traversal with a dummy `struct elf` only for endianness/printing context.

## `sources/bpf-next/tools/objtool/orc_gen.c`
- Purpose: generates deduplicated ORC unwind sections from analyzed instruction CFI.
- Important symbols: `struct orc_list_entry`, `orc_list_add()`, `alt_group_len()`, `orc_create()`.
- Dependencies: objtool check/ORC/warn APIs, kernel list helpers.
- Integration role: walks text sections/instructions, emits one ORC state per change plus section terminators, then creates `.orc_unwind` and paired IP/reloc sections.
- Risks/study notes: alternative groups are flattened byte-by-byte via `alt_group->cfi`; deduplication is purely `memcmp` on `struct orc_entry`, so padding/layout stability matters.

## `sources/bpf-next/tools/objtool/signal.c`
- Purpose: installs alternate signal stack and crash handler to report objtool stack overflows/crashes more reliably.
- Important symbols: `is_stack_overflow()`, `signal_handler()`, `read_stack_limit()`, `init_signal_handler()`.
- Dependencies: POSIX signals, `/proc/self/maps`, rlimits, objtool warning globals.
- Integration role: early runtime hardening used by `main()` before deeper analysis begins.
- Risks/study notes: stack-overflow detection assumes a single 4 KiB guard page below computed limit; handler uses async-signal-unsafe functions before final `write()` in a few places only indirectly avoided.

## `sources/bpf-next/tools/objtool/special.c`
- Purpose: parses ELF “special sections” describing runtime instruction alternatives/jump labels/exception-table redirects.
- Important symbols: `struct special_entry` table, `get_alt_entry()`, `special_get_alts()`, weak `arch_handle_alternative()`.
- Dependencies: arch special-section constants from `arch/special.h`, objtool ELF/warn helpers.
- Integration role: converts section entries plus relocations into normalized `struct special_alt` records consumed by analysis/livepatch code.
- Risks/study notes: parsing is relocation-driven; size mismatches or missing relocs are fatal. `_ASM_EXTABLE_EX` adjustment is a hard-coded special-case hack.

## `sources/bpf-next/tools/objtool/sync-check.sh`
- Purpose: developer script to detect divergence between tool-copied ABI/source files and kernel originals.
- Important symbols/config: `FILES`, `SYNC_CHECK_FILES`, `check()`/`check_2()`, `$SRCARCH` gating.
- Dependencies: shell, `diff`, repository layout assumptions (`../../kernel`, `../../tools`, `../objtool`).
- Integration role: keeps objtool/perf-side copies of kernel headers and x86 decoder sources synchronized.
- Risks/study notes: intentionally prints only warning plus suggested `diff -u`; x86 sync check ignores marked lines with `__ignore_sync_check__`.

## `sources/bpf-next/tools/objtool/trace.c`
- Purpose: implementation backing trace macros for CFI state and alternative traversal.
- Important symbols: global `trace`/`trace_depth`, `cfi_reg_name()`, `trace_insn_state()`, `trace_alt_begin()`, `trace_alt_end()`.
- Dependencies: `objtool/trace.h`, arch register-name table, disassembly output helpers.
- Integration role: renders high-signal state deltas instead of full state dumps, and shows alternative-entry/exit structure during analysis debugging.
- Risks/study notes: `cfi_reg_name()` uses a shared static buffer for synthetic names; callers that need stability must copy, as `trace_cfi_reg()` does via `strdup()`.

## `sources/bpf-next/tools/objtool/weak.c`
- Purpose: weak fallback implementations when ORC or KLP subcommands are not linked in.
- Important symbols: weak `orc_dump()`, `orc_create()`, `cmd_klp()`, `UNSUPPORTED()` macro.
- Dependencies: objtool public headers and stdio/errno.
- Integration role: permits reduced objtool builds without unresolved symbols.
- Risks/study notes: returns `ENOSYS` after printing; behavior is user-visible capability gating, not silent omission.

## `sources/bpf-next/tools/pcmcia/Makefile`
- Purpose: minimal build rules for pcmcia helper tools.
- Important symbols/config: `CC := $(CROSS_COMPILE)gcc`, `CFLAGS := -I../../usr/include`, `PROGS := crc32hash`.
- Dependencies: cross-compiler environment and exported kernel UAPI headers under `tools/usr/include`.
- Integration role: standalone utility build, separate from objtool/perf.
- Risks/study notes: no install/test targets; `clean` removes binaries only.

## `sources/bpf-next/tools/pcmcia/crc32hash.c`
- Purpose: tiny CLI computing CRC32-like hash for a single input string.
- Important symbols: `crc32()`, `main()`.
- Dependencies: libc only.
- Integration role: userland helper derived from kernel CRC code, likely for PCMCIA metadata/hash workflows.
- Risks/study notes: simplistic UX and error handling; algorithm starts from zero and prints lowercase hex without width padding.

## `sources/bpf-next/tools/perf/Makefile`
- Purpose: wrapper Makefile that delegates to `Makefile.perf` while auto-selecting parallelism and sanitizing passed variables.
- Important symbols/config: `JOBS` auto-detection, `FULL_O` canonicalization, `DEBUG` filtering, `print_msg`, `make` helper, special `clean` and build-test targets.
- Dependencies: GNU make, `getconf`/`grep`, repo `tests/make`.
- Integration role: top-level developer entrypoint for `tools/perf`.
- Risks/study notes: intentionally unexports `MAKEFLAGS`; only `DEBUG` is accepted from command line, other variables are normalized/dropped.

## `sources/bpf-next/tools/perf/arch/alpha/entry/syscalls/syscall.tbl`
- Purpose: Alpha syscall-number table consumed by perf tooling/generators.
- Important symbols/config: 4-column entries `<nr> common <name> <entry>` with many legacy `osf_*` compat names and `sys_ni_syscall` placeholders.
- Dependencies: kernel syscall-table parser conventions.
- Integration role: architecture metadata source for syscall-name/number handling within perf.
- Risks/study notes: sparse numbering and legacy aliases mean generators must preserve holes and obsolete names exactly.

## `sources/bpf-next/tools/perf/arch/arm/Makefile`
- Purpose: ARM perf arch fragment.
- Important symbols/config: `PERF_HAVE_JITDUMP := 1`.
- Dependencies: inherited perf build system.
- Integration role: advertises JIT dump support for ARM builds.
- Risks/study notes: no other arch-local knobs here.

## `sources/bpf-next/tools/perf/arch/arm/entry/syscalls/syscall.tbl`
- Purpose: ARM syscall table with `common/oabi/eabi` ABI distinctions and optional compat entrypoints.
- Important symbols/config: five-column format allows native plus OABI compat handler; preserves reserved/obsolete syscall slots.
- Dependencies: syscall-table generator/parser expectations.
- Integration role: source of ARM syscall metadata for perf tooling.
- Risks/study notes: ABI column semantics matter; comments document mutually exclusive `common/oabi/eabi` behavior that parsers must respect.

## `sources/bpf-next/tools/perf/arch/arm/include/arch-tests.h`
- Purpose: ARM test-suite declaration header.
- Important symbols: `extern struct test_suite *arch_tests[];`
- Dependencies: `struct test_suite` defined elsewhere.
- Integration role: lets perf test harness discover ARM-specific suites.
- Risks/study notes: intentionally minimal.

## `sources/bpf-next/tools/perf/arch/arm/include/dwarf-regs-table.h`
- Purpose: DWARF register-name table fragment for ARM.
- Important symbols: `arm_regstr_tbl[]` under `DEFINE_DWARF_REGSTR_TABLE`.
- Dependencies: included textually by `perf/util/dwarf-regs.c`.
- Integration role: human-readable register rendering for unwind/debug output.
- Risks/study notes: only 16 core regs are named; table size must match consumer expectations.

## `sources/bpf-next/tools/perf/arch/arm/include/perf_regs.h`
- Purpose: ARM perf-register ABI bridge.
- Important symbols/config: imports ARM UAPI register enum, declares `perf_regs_load()`, defines `PERF_REGS_MASK`, `PERF_REGS_MAX`, `PERF_SAMPLE_REGS_ABI`.
- Dependencies: `arch/arm/include/uapi/asm/perf_regs.h`.
- Integration role: shared header for unwind tests and libunwind mapping.
- Risks/study notes: mask assumes `PERF_REG_ARM_MAX < 64`.

## `sources/bpf-next/tools/perf/arch/arm/tests/arch-tests.c`
- Purpose: registers ARM-specific perf tests.
- Important symbols: `arch_tests[]` includes `suite__dwarf_unwind` conditionally and always `suite__vectors_page`.
- Dependencies: test harness headers.
- Integration role: discovery list consumed by perf tests framework.
- Risks/study notes: compile-time gating means unwind coverage disappears silently if DWARF unwind support is off.

## `sources/bpf-next/tools/perf/arch/arm/tests/dwarf-unwind.c`
- Purpose: builds a synthetic user-regs + user-stack sample for ARM unwind tests.
- Important symbols: `sample_ustack()`, `test__arch_unwind_sample()`.
- Dependencies: perf sample/thread/map APIs plus arch `perf_regs_load()`.
- Integration role: architecture-specific hook feeding generic unwind test logic.
- Risks/study notes: copies raw userspace stack memory from current SP; assumes mapped readable stack and fixed `STACK_SIZE` cap.

## `sources/bpf-next/tools/perf/arch/arm/tests/regs_load.S`
- Purpose: ARM assembly helper capturing current register state into a `u64` array for tests.
- Important symbols: `perf_regs_load`.
- Dependencies: ARM calling convention, `linux/linkage.h`, offsets matching `perf_regs.h` enum order.
- Integration role: supplies realistic register dumps for unwind validation.
- Risks/study notes: stores 32-bit registers into 64-bit slots with 8-byte stride; saves PC as LR to skip the helper frame intentionally.

## `sources/bpf-next/tools/perf/arch/arm/tests/vectors-page.c`
- Purpose: test that ARM vectors page mapping exists.
- Important symbols: `test__vectors_page()`, `DEFINE_SUITE("Vectors page", vectors_page)`.
- Dependencies: `util/find-map.c`, debug/test harness, kernel config expectation `CONFIG_KUSER_HELPERS`.
- Integration role: small environment sanity test for ARM user helper mapping.
- Risks/study notes: directly includes a `.c` implementation file, so build/link model depends on that style.

## `sources/bpf-next/tools/perf/arch/arm/util/auxtrace.c`
- Purpose: ARM-side AUX trace recorder selection and 32-bit AUX mmap head/tail access helpers.
- Important symbols: PMU discovery helpers for ETM/SPE/HiSilicon PTT, `auxtrace_record__init()`, `compat_auxtrace_mmap__read_head()`, `compat_auxtrace_mmap__write_tail()`.
- Dependencies: perf PMU/evlist infra, sysfs, ARM asm for `ldrd/strd`, per-feature record init functions.
- Integration role: chooses exactly one active AUX trace backend and exposes compat mmap access for 32-bit ARM.
- Risks/study notes: concurrent AUX trace backends are explicitly rejected; PMU discovery for SPE/PTT is sysfs/name based and can partially fail.

## `sources/bpf-next/tools/perf/arch/arm/util/cs-etm.c`
- Purpose: CoreSight ETM/ETMv4/ETE recording backend for perf on ARM.
- Important symbols/config: version detection (`cs_etm_get_version()`), option validation (`cs_etm_validate_*`), recording setup (`cs_etm_recording_options()`), metadata synthesis/fill (`cs_etm_info_fill()` and helpers), snapshot lifecycle, `cs_etm_record_init()`, default attr config.
- Dependencies: perf auxtrace/event/session/PMU infrastructure, sysfs metadata files, CoreSight PMU constants, page-size helpers.
- Integration role: configures ETM events, validates requested timestamp/contextid support per CPU, manages AUX buffers, and emits session metadata consumed by decoders.
- Risks/study notes: many paths rely on sysfs file presence/content; CPU-map intersection logic is careful but complex; metadata format encodes tracer version per CPU, so decoder compatibility depends on these layout constants staying aligned.

## `sources/bpf-next/tools/perf/arch/arm/util/cs-etm.h`
- Purpose: declaration header for ARM CoreSight ETM recorder init.
- Important symbols: `cs_etm_record_init(int *err)`.
- Dependencies: `struct auxtrace_record`.
- Integration role: narrow interface used by `auxtrace.c`.
- Risks/study notes: none beyond standard header contract.

## `sources/bpf-next/tools/perf/arch/arm/util/pmu.c`
- Purpose: ARM perf PMU arch-specific initialization.
- Important symbols: `perf_pmu__arch_init()`.
- Dependencies: CoreSight/ARM SPE/HiSi PTT names, PMU and CPU-map utilities, arm64 mem-events header for SPE.
- Integration role: tags PMUs as selectable auxtrace-capable and fixes broken PMU CPU maps by intersecting with online CPUs.
- Risks/study notes: on `__aarch64__`, ARM-side file also configures SPE/PTT, so this source is shared across arm/arm64 build contexts.

## `sources/bpf-next/tools/perf/arch/arm/util/unwind-libunwind.c`
- Purpose: map libunwind ARM register IDs to perf’s ARM register IDs.
- Important symbols: `libunwind__arch_reg_id()`.
- Dependencies: libunwind constants, perf regs header, debug output.
- Integration role: adapter for libunwind-backed stack unwinding.
- Risks/study notes: invalid inputs are logged and return `-EINVAL`; mapping is explicit and limited to core registers.

## `sources/bpf-next/tools/perf/arch/arm64/Makefile`
- Purpose: ARM64 perf arch fragment.
- Important symbols/config: `PERF_HAVE_JITDUMP := 1`.
- Dependencies: perf build system.
- Integration role: enables JIT dump support for arm64 builds.
- Risks/study notes: no additional build flags here.

## `sources/bpf-next/tools/perf/arch/arm64/entry/syscalls/syscall_32.tbl`
- Purpose: AArch32 compat syscall table for arm64.
- Important symbols/config: `<nr> <abi> <name> <entry> [compat entry]`, mostly mirroring native ARM EABI syscalls but with explicit compat handlers where arm64 differs.
- Dependencies: syscall table parsers/generators.
- Integration role: syscall metadata source for perf when handling 32-bit compat tasks on arm64.
- Risks/study notes: comments state sync relationship with ARM native table; drift would cause naming/dispatch inconsistencies.

## `sources/bpf-next/tools/perf/arch/arm64/entry/syscalls/syscall_64.tbl`
- Purpose: arm64/generic modern syscall-number table with ABI tags like `common`, `32`, `64`, `time32`, and arch-private ranges.
- Important symbols/config: multi-ABI duplicate entries per number, reserved gaps, special arch-specific slots 244-259.
- Dependencies: parser must understand tag semantics, duplicate-number rows, and optional compat entry points.
- Integration role: authoritative syscall metadata for arm64 perf tooling.
- Risks/study notes: more structurally complex than simpler tables; generators must preserve per-tag dispatch, not assume unique syscall number rows.

## `sources/bpf-next/tools/perf/arch/arm64/include/arch-tests.h`
- Purpose: arm64 perf test declarations.
- Important symbols: forward `struct test_suite`, `test__cpuid_match()`, `extern struct test_suite *arch_tests[]`.
- Dependencies: test harness definitions.
- Integration role: header for arch-local test registration and direct test prototype use.
- Risks/study notes: exposes only CPUID test explicitly.

## `sources/bpf-next/tools/perf/arch/arm64/include/dwarf-regs-table.h`
- Purpose: DWARF register-name table fragment for arm64.
- Important symbols: `aarch64_regstr_tbl[]` under `DEFINE_DWARF_REGSTR_TABLE`.
- Dependencies: textual inclusion by common dwarf-regs code.
- Integration role: register-name rendering for unwind/debug features.
- Risks/study notes: names only general-purpose regs plus LR/SP.

## `sources/bpf-next/tools/perf/arch/arm64/include/perf_regs.h`
- Purpose: arm64 perf-register ABI bridge.
- Important symbols/config: temporary macro alias `perf_event_arm_regs` for UAPI include compatibility, `perf_regs_load()`, `PERF_REGS_MASK/MAX`, 64-bit regs ABI constant.
- Dependencies: arm64 UAPI perf-regs header.
- Integration role: shared by unwind tests, libunwind adapter, and record options helpers.
- Risks/study notes: macro aliasing around the include is a compatibility shim worth remembering when tracing build issues.

## `sources/bpf-next/tools/perf/arch/arm64/tests/arch-tests.c`
- Purpose: arm64 test-suite registration.
- Important symbols: `DEFINE_SUITE("arm64 CPUID matching", cpuid_match)`, `arch_tests[]`.
- Dependencies: test harness and optional DWARF unwind suite.
- Integration role: exposes arm64-specific tests to perf test runner.
- Risks/study notes: extra blank line only; semantics are straightforward.

## `sources/bpf-next/tools/perf/arch/arm64/tests/cpuid-match.c`
- Purpose: unit test for CPUID string comparison/version matching rules.
- Important symbols: `test__cpuid_match()`.
- Dependencies: `strcmp_cpuid_str()` from `util/header.h`.
- Integration role: validates arm64 CPU matching used by feature selection and metadata lookup.
- Risks/study notes: encodes semantics that higher revision/variant of same CPU should match lower minimum requirement, but not vice versa.

## `sources/bpf-next/tools/perf/arch/arm64/tests/dwarf-unwind.c`
- Purpose: arm64 analogue of ARM unwind sample builder.
- Important symbols: `sample_ustack()`, `test__arch_unwind_sample()`.
- Dependencies: perf sample/thread/map APIs and arm64 `perf_regs_load()`.
- Integration role: feeds generic unwind tests with arch-specific stack/register capture.
- Risks/study notes: same raw-current-stack-copy behavior and fixed-size cap as ARM version.

## `sources/bpf-next/tools/perf/arch/arm64/tests/regs_load.S`
- Purpose: arm64 assembly helper storing current GPRs, SP, and a synthetic PC into a buffer.
- Important symbols: `perf_regs_load`, `STR_REG`/`LDR_REG`.
- Dependencies: AArch64 ABI and register numbering matching `perf_regs.h`.
- Integration role: supplies realistic register state for unwind tests.
- Risks/study notes: saves PC as LR and restores `x1` from memory before `ret`; helper assumes zeroed buffer and stable slot layout.

## `sources/bpf-next/tools/perf/arch/arm64/util/arm-spe.c`
- Purpose: Arm SPE auxtrace recording backend for perf on arm64.
- Important symbols/config: CPU-map discovery, per-session metadata size/fill, default/sample-period selection, event setup, AUX buffer sizing, snapshot support, wrap detection (`arm_spe_buffer_has_wrapped()` / `arm_spe_find_snapshot()`), recorder init/default config.
- Dependencies: perf auxtrace/event/session/PMU infrastructure, sysfs PMU caps, CPUID helpers, page size, libc compat `reallocarray`.
- Integration role: configures SPE events, emits decoder metadata, manages full-trace vs snapshot buffer behavior, and tracks per-mmap wrap state.
- Risks/study notes: wrap detection heuristics rely on zero-filled fresh mmap pages and a 512-byte watermark; frequency-based sampling is explicitly rejected in favor of period-based configuration.

## `sources/bpf-next/tools/perf/arch/arm64/util/header.c`
- Purpose: arm64 CPU ID acquisition and comparison helpers.
- Important symbols: `_get_cpuid()`, `get_cpuid()`, `get_cpuid_str()`, `strcmp_cpuid_str()`.
- Dependencies: sysfs mountpoint helper, `perf_cpu_map`, MIDR bitfield macros.
- Integration role: supports PMU/decoder decisions and tests that need CPU model/version matching.
- Risks/study notes: `get_cpuid()` leaks `perf_cpu_map` on early success in the visible code path; comparison logic masks out variant/revision first, then treats revision as semver-like `(variant, revision)` ordering.

## `sources/bpf-next/tools/perf/arch/arm64/util/hisi-ptt.c`
- Purpose: HiSilicon PTT auxtrace recording backend.
- Important symbols: metadata size/fill, AUX mmap sizing, recording options, reference clock, init/free functions.
- Dependencies: perf auxtrace/event/session/PMU infrastructure, `rdtsc()` abstraction, page-size helpers.
- Integration role: configures one PTT event as full auxtrace, front-loads it in evlist, adds dummy tracking event, and emits minimal session metadata.
- Risks/study notes: only one PTT event is supported; error string `"HISI_PTT_PMU_NAME "x"` looks slightly awkward but functional; metadata is intentionally small compared with ETM/SPE.

## `sources/bpf-next/tools/perf/arch/arm64/util/machine.c`
- Purpose: arch-specific record option tweak for arm64 callchain capture.
- Important symbols: `arch__add_leaf_frame_record_opts()`.
- Dependencies: `record_opts`, arm64 register IDs.
- Integration role: ensures LR is sampled so leaf-frame callchains can be reconstructed.
- Risks/study notes: single-bit mutation only; assumes LR is sufficient/desired extra context.

## `sources/bpf-next/tools/perf/arch/arm64/util/mem-events.c`
- Purpose: arm64 perf memory-event templates backed by SPE auxtrace.
- Important symbols: `perf_mem_events_arm[]` with load/store/load+store format strings.
- Dependencies: common perf memory-event structures.
- Integration role: lets generic perf mem mode synthesize ARM SPE event strings with `ts_enable`, `pa_enable`, filters, and optional latency.
- Risks/study notes: templates hardcode SPE-specific syntax and assume PMU name substitution by caller.

## `sources/bpf-next/tools/perf/arch/arm64/util/mem-events.h`
- Purpose: declaration of arm64 memory-event template table.
- Important symbols: `extern struct perf_mem_event perf_mem_events_arm[...]`.
- Dependencies: common perf memory-event type.
- Integration role: shared declaration for PMU init and other users.
- Risks/study notes: none beyond keeping array size aligned with enum.

## `sources/bpf-next/tools/perf/arch/arm64/util/pmu.c`
- Purpose: arm64 helper to read core PMU “slots per cycle”.
- Important symbols: `tool_pmu__cpu_slots_per_cycle()`.
- Dependencies: PMU discovery, fs helpers, `filename__read_ull`.
- Integration role: exposes microarchitectural slot-count capability to higher perf tooling.
- Risks/study notes: silently returns 0 if PMU or sysfs data is unavailable.

## `sources/bpf-next/tools/perf/arch/arm64/util/tsc.c`
- Purpose: arm64 timestamp-counter implementation using virtual counter register.
- Important symbols: `rdtsc()`.
- Dependencies: inline asm `mrs cntvct_el0`, common `util/tsc.h`.
- Integration role: time/reference source for auxtrace recorders like HiSilicon PTT.
- Risks/study notes: comment notes counter may be narrower than 64 bits on older ARMv8 revisions despite `u64` return.

## `sources/bpf-next/tools/perf/arch/arm64/util/unwind-libunwind.c`
- Purpose: arm64 libunwind register-ID adapter.
- Important symbols: `LIBUNWIND__ARCH_REG_ID()`.
- Dependencies: optionally libunwind/perf regs/unwind headers when not building remote-unwind mode; always uses debug/error conventions via return codes.
- Integration role: trivial identity mapping because perf and libunwind arm64 register numbering align.
- Risks/study notes: validates against `PERF_REG_ARM64_EXTENDED_MAX`; naming is uppercase macro-style, likely matching build-time wrapper expectations.
