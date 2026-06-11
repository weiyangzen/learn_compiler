## `sources/bpftrace/tests/type_resolver.cpp`
Purpose: end-to-end tests for bpftrace’s type resolution pass, covering variable/map promotion, `typeof`, `typeinfo`, comptime evaluation, unary/binary ops, casts, macro behavior in type contexts, and for-loop scoping. Key helpers are `TypeResolverHarness::test()` for constructing a pass pipeline and extracting `ast::TypeMap`, plus `var_type()`, `map_val_type()`, and `map_key_type()` for querying resolved types from the AST without structural matchers.

Dependencies: parser and AST passes (`CreateParsePass`, macro expansion, clang parse, literal folding, builtins, map sugar, named params, type resolver), mock `BPFtrace`, `TypeMap`, and `CollectNodes`. Integration role: this is the main regression suite for the type graph and promotion rules, especially cross-node propagation between variables, maps, records, tuples, castable map types like `sum_t`, and lock semantics introduced by `typeinfo`/`sizeof`.

Risks/study notes: the file is effectively executable spec for the resolver; changes in promotion, locking, or diagnostics will ripple broadly here. Pay attention to cases asserting referenced variables/maps do not resize when a container type widens, and to error-only tests where success depends on exact diagnostic timing rather than only final type state.

## `sources/bpftrace/tests/type_system.cpp`
Purpose: smoke/change-detector test for the type-system pass that builds `ast::TypeMetadata` from mock bitcode/modules. The single `basic` test runs `CreateTypeSystemPass()`, stringifies every discovered global/type/function entry, and checks membership in a large expected set.

Dependencies: `ast::PassManager`, `ast::BitcodeModules`, `CreateTypeSystemPass()`, and `get_mock_function_info()`. Integration role: guards the ABI-visible type inventory emitted by the type system, including structs, arrays, pointers, function signatures, iterator helpers, and a data marker symbol.

Risks/study notes: this is intentionally broad and brittle; any mock DWARF/IR evolution can break it. Because duplicate printable names are skipped via `removed`, it detects membership but not multiplicity or ordering.

## `sources/bpftrace/tests/types.cpp`
Purpose: unit tests for `SizedType` stringification via `operator<<`. `to_str()` centralizes rendering and the test exercises scalar ints, strings, inet/buffer, pointers, arrays, tuples, map aggregate pseudo-types (`sum_t`, `avg_t`, etc.), stacks, timestamps, symbols, and sentinel types like `none`/`void`.

Dependencies: `types.h`, `struct.h`, and the `Create*` constructors for `SizedType` instances. Integration role: locks down the textual type format used in diagnostics, typeinfo, and probably user-visible output.

Risks/study notes: formatting is semantically important here; even cosmetic printer changes will fail tests. The buffer test documents hidden metadata headroom (`CreateBuffer(10)` prints `buffer[14]`), which is easy to forget.

## `sources/bpftrace/tests/unstable_feature.cpp`
Purpose: verifies the unstable-feature analysis pass respects config flags and emits warnings/errors for gated features. `test()` builds a minimal parse + config + unstable-feature pipeline and checks diagnostics content.

Dependencies: `CreateParsePass()`, `CreateConfigPass()`, `CreateUnstableFeaturePass()`, mock `BPFtrace`, and gtest/gmock string matching. Integration role: ties feature usage in source syntax (`tseries`, address-of, optionally `dw_ustack`) to config enforcement.

Risks/study notes: the expected messages are user-facing and string-sensitive. Conditional coverage under `#ifdef HAVE_DW_UNWIND` means behavior differs by build configuration.

## `sources/bpftrace/tests/utils.cpp`
Purpose: broad regression suite for utility helpers spanning string splitting, wildcard matching, binary path resolution, path normalization, cgroup discovery, kernel config parsing, env handling, PATH lookup, process lookup, numeric helpers, similarity heuristics, GFP flag formatting, and suffix-aware path matching. The file also contains local helpers like `with_env()`, `symlink_test_binary()`, and `get_working_path()` to isolate filesystem/environment side effects.

Dependencies: many utility headers under `util/` and `symbols/`, POSIX filesystem/syscall APIs, `std::filesystem`, and gtest/gmock. Integration role: protects low-level behavior relied on across CLI, probe resolution, runtime environment inspection, and formatting layers.

Risks/study notes: several tests are environment-dependent or “hacky” by comment, especially `find_near_self`, real cgroup hierarchy checks, and filesystem permissions/executability behavior. `with_env()` is worth studying because it explicitly guards against nested environment mutation invalidating previous `getenv` pointers.

## `sources/bpftrace/tools/CMakeLists.txt`
Purpose: installs all `*.bt` scripts in `tools/` as executable programs under `${CMAKE_INSTALL_DATAROOTDIR}/bpftrace/tools`. It also descends into `old/`.

Dependencies: CMake `file(GLOB ...)`, `install(PROGRAMS ...)`, and the child `old` directory. Integration role: packages shipped example/helper bpftrace scripts.

Risks/study notes: `GLOB` makes the install set implicit, so additions/removals happen by filename rather than explicit manifest. Using `PROGRAMS` preserves executable semantics for top-level tools.

## `sources/bpftrace/tools/old/CMakeLists.txt`
Purpose: installs legacy `*.bt` scripts from `tools/old`. Unlike the parent, it uses `install(FILES ...)`.

Dependencies: simple CMake glob + install. Integration role: keeps older scripts packaged separately under `.../tools/old`.

Risks/study notes: difference between `PROGRAMS` and `FILES` suggests old scripts may not be expected to be executable. Same `GLOB` caveat applies.

## `sources/elfutils/.forgejo/workflows/check-debian.yaml`
Purpose: Forgejo CI workflow for Debian-based build/test coverage on pull requests. It bootstraps packages, clones the PR ref, runs `autoreconf`, `configure`, `make`, `make check`, `make distcheck`, then reruns tests with valgrind and UBSan enabled.

Dependencies: Debian runner image, apt package set, autotools project layout, and `tests/test-suite.log` for failure surfacing. Integration role: exercises the full autotools build and distribution flow plus sanitizer/valgrind modes.

Risks/study notes: package install list is large and version-sensitive; CI breakage can come from distro churn as much as source changes. `make check || (cat ...; false)` is the main diagnostic hook.

## `sources/elfutils/.forgejo/workflows/check-fedora.yaml`
Purpose: Fedora counterpart to the Debian workflow. It performs build/test plus `make rpmbuild`, with a disabled helgrind/thread-safety stage documented inline.

Dependencies: Fedora runner, `yum`, RPM toolchain, autotools, and similar test-suite logging. Integration role: validates Fedora packaging and catches distro-specific dependency/build issues.

Risks/study notes: the commented helgrind block documents known instability in containerized runs; that is useful provenance if thread-safety testing is revived. Like the Debian workflow, infra drift is a real failure mode.

## `sources/elfutils/AUTHORS.sh`
Purpose: generates an AUTHORS list from git history using canonicalized names from `.mailmap`. It supports full history or an optional revision range argument.

Dependencies: `git shortlog`, `sed`, `cut`, `sort`, `uniq`. Integration role: release/metadata maintenance script rather than build logic.

Risks/study notes: output depends on repository history and mailmap cleanliness. The `cut -b8-` assumption is format-sensitive to `git shortlog -s`.

## `sources/elfutils/Makefile.am`
Purpose: top-level automake file for elfutils. It declares subdirectories, distributed artifacts, distcheck/rpmbuild targets, and optional coverage generation under `GCOV`.

Dependencies: `config/eu.am`, autotools variables, lcov/genhtml toolchain, and the project’s subdir structure. Integration role: central build orchestration for library, tools, docs, tests, RPM packaging, and coverage.

Risks/study notes: coverage logic carries compatibility branching via `LCOV_OLD` and multiple `--prefix` paths to normalize source/build roots. `.NOTPARALLEL` at the end is globally significant and can hide latent parallel-build issues.

## `sources/elfutils/backends/Makefile.am`
Purpose: builds the backend archive libraries aggregating per-architecture EBL implementations. It enumerates supported modules, maps each to source lists, emits both normal and PIC archives, and creates a manifest of backend objects.

Dependencies: `config/eu.am`, libebl/libasm/libelf/libdw headers, architecture-specific `.c` files, and relocation definition files in `EXTRA_DIST`. Integration role: this is the index tying backend implementations into the elfutils build.

Risks/study notes: source lists are manually curated, so adding a backend hook requires touching this file. The special `m68k_corenote_no_Wpacked_not_aligned` flag documents a compiler-warning exception that matters for note layout code.

## `sources/elfutils/backends/aarch64_cfi.c`
Purpose: encodes ABI-default DWARF CFI for AArch64 in `aarch64_abi_cfi()`. It initializes CFA, marks callee-saved GPRs/FPRs with `DW_CFA_same_value`, restores SP from CFA, and sets LR as the return-address register.

Dependencies: DWARF CFA opcodes and `libebl_CPU.h` backend hook conventions. Integration role: fallback unwind metadata when explicit CFI is absent or when tooling needs ABI defaults.

Risks/study notes: the code hardcodes register numbers and `data_alignment_factor = -4`; correctness depends on the backend’s DWARF numbering model. Comments cite the exact ARM ABI docs and are the only local spec breadcrumb.

## `sources/elfutils/backends/aarch64_corenote.c`
Purpose: describes AArch64 Linux core-note register layouts and extra note item tables. It maps `NT_PRSTATUS`, FP regs, TLS, syscall, MTE, PAC, and HW breakpoint/watch notes into `Ebl_Register_Location`/`Ebl_Core_Item` arrays, then delegates common parsing to `linux-core-note.c`.

Dependencies: ELF note constants, struct-offset macros from `linux-core-note.c`, and backend macros like `EXTRA_ITEMS`. Integration role: makes readelf/libebl understand AArch64 core dumps beyond the base register set.

Risks/study notes: offsets and sizes are ABI-critical; small mistakes silently corrupt decoded registers. The explicit invisible padding item in HW breakpoint/watch groups is a notable workaround for formatter iteration behavior.

## `sources/elfutils/backends/aarch64_init.c`
Purpose: registers the full AArch64 backend hook set in `aarch64_init()`: relocations, register info, core notes, simple reloc typing, return-value ABI, dynamic tag/section helpers, ABI CFI, sample/tid register fetch, cached perf register mapping, and unwinding. It also sets `frame_nregs = 97` and perf frame masks.

Dependencies: `common-reloc.c`, `libebl_PERF_FLAGS.h`, and all AArch64 hook implementations. Integration role: the backend entrypoint wiring architecture-specific behavior into `Ebl`.

Risks/study notes: comments explain the 97-register frame model; that number must stay consistent with `aarch64_register_info()` and sampling code. The perf mask currently ORs ARM compat bits, which is intentional but a potential subtlety.

## `sources/elfutils/backends/aarch64_initreg.c`
Purpose: fetches live AArch64 registers from a traced thread via `ptrace(PTRACE_GETREGSET)`. It loads general regs, optionally PAC mask, exposes PC via pseudo-register `-1`, PAC instruction mask via `-2`, and truncates FP/SIMD state into 32 `Dwarf_Word` values.

Dependencies: Linux ptrace/user register structs, `NT_PRSTATUS`, `NT_ARM_PAC_MASK`, `NT_FPREGSET`, and the `setfunc` callback contract. Integration role: seeds unwinding/inspection from a live process.

Risks/study notes: PAC mask fallback only zeroes `insn_mask`; other fields are left unused. FP register extraction masks with `0xFFFFFFFF`, so only low 32 bits are preserved despite comment claiming 64-bit usage; that mismatch deserves scrutiny.

## `sources/elfutils/backends/aarch64_initreg_sample.c`
Purpose: populates AArch64 DWARF registers from a perf-style register sample and extracts `sp`/`pc`. `aarch64_set_initial_registers_sample()` remaps sampled registers into a fixed 33-slot DWARF array and only emits caller-scratch `x0..x18` if any scratch register was present.

Dependencies: generic sample helpers from `libebl_CPU.h`, perf register mapping supplied by the backend, and `setfunc`. Integration role: supports unwinding from sampled rather than ptraced register state.

Risks/study notes: PAC stripping is explicitly unimplemented and called out as a future issue for unwinding authenticated return addresses. FP registers are skipped entirely.

## `sources/elfutils/backends/aarch64_regs.c`
Purpose: maps AArch64 DWARF register numbers to names, sets, bit widths, and DWARF types. It covers `x0..x30`, `sp`, `elr`, `ra_sign_state`, and `v0..v31`, returning zero for gaps/reserved ranges.

Dependencies: `vsnprintf`, DWARF attribute encodings, and `libebl_CPU.h`. Integration role: user-visible register naming for diagnostics/readelf plus backend metadata for unwind logic.

Risks/study notes: returning `128` when `name == NULL` exposes the backend’s max register count, which must stay aligned with `frame_nregs` expectations. `regno 32` deliberately returns unnamed/zero, so callers must tolerate holes.

## `sources/elfutils/backends/aarch64_reloc.def`
Purpose: declarative list of AArch64 relocation types and which ELF file classes may legally use them (`REL`, `EXEC`, `DYN`). It feeds `common-reloc.c` via macro expansion.

Dependencies: `RELOC_TYPE` consumer macros from `common-reloc.c`. Integration role: source of truth for relocation-name lookup, validation, and special predicates (`NONE`, `RELATIVE`, `COPY`).

Risks/study notes: this file is pure data, but omissions or wrong usage masks change loader/checker behavior globally. It includes TLS and TLSDESC families, so ABI coverage is broad.

## `sources/elfutils/backends/aarch64_retval.c`
Purpose: computes DWARF location expressions for AArch64 function return values. It implements HFA detection (`hfa_type`, `member_is_fp`), scalar/aggregate classification, and chooses between GPR, SIMD/HFA, or by-reference return conventions.

Dependencies: libdw DIE inspection APIs, DWARF ops, and AArch64 ABI rules. Integration role: used by tooling that wants ABI-accurate return-value locations from function type DIEs.

Risks/study notes: this is dense ABI logic with recursive type analysis across arrays/structs/unions. There is a likely precedence bug in `if ((i = dwarf_child (ftypedie, &member) != 0))`, which assigns a boolean result rather than the actual return code.

## `sources/elfutils/backends/aarch64_symbol.c`
Purpose: implements AArch64-specific symbolic checks and naming: simple reloc typing, `_GLOBAL_OFFSET_TABLE_` placement validation, `$d` data-marker recognition, dynamic tag names/checks, and section type naming. It is mostly validation/pretty-print logic.

Dependencies: ELF section/symbol iteration APIs and backend macros. Integration role: improves readelf/libebl correctness for AArch64 ELF semantics and diagnostics.

Risks/study notes: GOT validation walks all sections to confirm the symbol lies in `.got` even if associated with `.got.plt`. Data-marker detection is strict on binding/type/size and intentionally only recognizes zero-sized local notype markers.

## `sources/elfutils/backends/aarch64_unwind.c`
Purpose: fallback unwinder for AArch64 when no CFI is present. It reads current LR/FP/SP, uses frame-pointer conventions to recover previous LR/FP/SP from memory, updates register state, and considers unwind valid if stack grows monotonically or FP is zero.

Dependencies: backend unwind hook contract (`setfunc`, `getfunc`, `readfunc`) and fixed FP/LR/SP offsets. Integration role: heuristic unwinding path for frame-pointer-based code.

Risks/study notes: this is intentionally lossy and non-fatal on partial failure; it may advance with a valid LR but invalid FP chain. No PAC stripping occurs here either, which can matter on authenticated return addresses.

## `sources/elfutils/backends/alpha_auxv.c`
Purpose: decodes Alpha `AT_HWCAP` auxv entries into a bitfield format string. `EBLHOOK(auxv_info)` only recognizes `AT_HWCAP`.

Dependencies: auxv hook contract and elfutils’ bitfield formatting convention. Integration role: powers pretty-printing of Alpha hardware capability notes.

Risks/study notes: format strings are compact and positional; correctness depends on bit ordering matching kernel ABI exactly.

## `sources/elfutils/backends/alpha_corenote.c`
Purpose: describes Alpha Linux core-note register layouts for general and FP registers, then defers parsing to `linux-core-note.c`. `prstatus_regs` maps GPRs, PC, and the `unique` register; `fpregset_regs` maps FP regs.

Dependencies: ELF note parsing infrastructure and fixed ABI offsets. Integration role: core-dump decoding for Alpha targets.

Risks/study notes: comments/header say “PowerPC specific core note handling,” which is stale and misleading. Otherwise the file is data-driven and offset-sensitive.

## `sources/elfutils/backends/alpha_init.c`
Purpose: backend entrypoint wiring Alpha relocations, dynamic tags, simple reloc typing, return-value ABI, section/symbol checks, register info, core-note parsing, and auxv decoding into `Ebl`. It also sets `sysvhash_entrysize`.

Dependencies: `common-reloc.c` and the Alpha hook implementations. Integration role: central registration for all Alpha-specific ELF/libdw behavior.

Risks/study notes: this backend does not set unwind/sample hooks here, so functionality is narrower than newer architectures. Hook completeness should be compared against caller expectations before extending.

## `sources/elfutils/backends/alpha_regs.c`
Purpose: maps Alpha DWARF register numbers to symbolic names, types, and sets for integer/FPU/address registers. It handles named aliases like `ra`, `gp`, `sp`, `pc`, and `unique`.

Dependencies: string ops and DWARF encodings. Integration role: user-facing register naming plus metadata for debuggers/readelf.

Risks/study notes: the function mixes manual character assembly with `stpcpy` fast paths; register-count and `namelen` assumptions are tight. `name == NULL` returns `67`, revealing the backend’s register-space upper bound.

## `sources/elfutils/backends/alpha_reloc.def`
Purpose: declarative Alpha relocation inventory and valid ELF object uses. It is consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: shared source for relocation naming/validation across the Alpha backend.

Risks/study notes: `COPY` is marked `0` rather than `EXEC|DYN`, unlike many backends, so consumers rely on this file for policy, not just naming.

## `sources/elfutils/backends/alpha_retval.c`
Purpose: resolves Alpha function return-value locations based on DWARF type info. Scalars/pointers typically use `$0` or FP regs, while aggregates are returned indirectly via hidden storage pointer in `$0`.

Dependencies: libdw DIE inspection, predefined `Dwarf_Op` sequences, and ABI size/encoding rules. Integration role: ABI-aware return-value reconstruction for debuggers and analyzers.

Risks/study notes: the function treats large or unsupported floating/complex types as aggregates. The fallback `-2` return is a soft “unknown but maybe valid” status rather than a hard parser error.

## `sources/elfutils/backends/alpha_symbol.c`
Purpose: Alpha-specific ELF validation and naming helpers: dynamic tag naming/checking, simple reloc typing, section-flag validation, special-section handling for old writable PLTs, special-symbol handling for `_GLOBAL_OFFSET_TABLE_`, and `st_other` bit validation.

Dependencies: ELF dynamic/section iteration and Alpha ELF constants. Integration role: enforces Alpha-specific ELF correctness rules beyond generic libelf checks.

Risks/study notes: `alpha_check_special_section()` embeds legacy PLT heuristics tied to `DT_PLTGOT` and `DT_ALPHA_PLTRO`; this is subtle compatibility logic. `st_other` validation is bit-pattern-specific and easy to regress.

## `sources/elfutils/backends/arc_init.c`
Purpose: initializes the ARC backend with relocation, machine-flag, simple reloc typing, and section-type hooks, and sets `frame_nregs = 146`. It includes architecture reference comments pointing to ARC ABI docs.

Dependencies: `common-reloc.c` and ARC symbol helpers. Integration role: minimal ARC backend registration.

Risks/study notes: compared with other backends, ARC has a small hook surface here; unwinding/register/core-note support is absent in this subset. The large `frame_nregs` comes directly from GCC DWARF register count assumptions.

## `sources/elfutils/backends/arc_reloc.def`
Purpose: relocation inventory for ARC with use masks for relocatable/executable/shared objects. Consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: backbone of ARC relocation-name and validity logic.

Risks/study notes: many ARC reloc names are numeric or encoding-shaped (`S21H_PCREL`, `N32_ME`), so keeping them aligned with the ABI spec matters for diagnostics and validators.

## `sources/elfutils/backends/arc_symbol.c`
Purpose: ARC-specific validation and naming helpers. It checks machine flags, maps a few simple relocation types to ELF scalar widths, and names `SHT_ARC_ATTRIBUTES`.

Dependencies: ELF constants and backend hook conventions. Integration role: supplements the generic relocation table with ELF-format validation.

Risks/study notes: `arc_machine_flag_check()` only enforces no reserved bits outside `EF_ARC_ALL_MSK`; more semantic validation is not present here. The simple reloc map only covers 8/16/32-bit relocations.

## `sources/elfutils/backends/arm_attrs.c`
Purpose: decodes ARM AEABI object attributes by tag and, for many tags, by enumerated value. `arm_check_object_attribute()` recognizes the `"aeabi"` vendor and assigns readable tag/value names.

Dependencies: string comparison, DWARF types, and ARM EABI tag/value conventions. Integration role: pretty-printing and validation of `.ARM.attributes`.

Risks/study notes: the tag table is hardcoded and partial; unknown tags simply return `false`. `KNOWN_VALUES` only populates `value_name` when the numeric value fits the local table, so callers must tolerate missing names.

## `sources/elfutils/backends/arm_auxv.c`
Purpose: decodes ARM `AT_HWCAP` into a bitfield string list. Only `AT_HWCAP` is handled.

Dependencies: auxv hook contract. Integration role: human-readable ARM hardware capability display.

Risks/study notes: bit names are legacy/kernel-ABI specific and intentionally terse. Missing newer HWCAP2-style handling means coverage is limited to this one auxv entry.

## `sources/elfutils/backends/arm_cfi.c`
Purpose: emits ABI-default DWARF CFI for ARM. It sets CFA from SP, restores SP from CFA, preserves callee-saved GPRs and VFP callee-saved regs, and aliases PC to LR by default.

Dependencies: DWARF CFA ops and ARM DWARF register numbering. Integration role: fallback unwind defaults for ARM code.

Risks/study notes: `data_alignment_factor = 4` is notable because many other backends use negative stack growth factors. The two-byte ULEB encoding macro for VFP reg numbers is a local encoding detail worth understanding before edits.

## `sources/elfutils/backends/arm_corenote.c`
Purpose: declares ARM Linux core-note register layouts, including GPR/CPSR, old FP regs, and extra `NT_ARM_VFP` notes. It then relies on `linux-core-note.c` for common note parsing.

Dependencies: ELF note constants, ABI offsets, and extra-note macros. Integration role: makes ARM core dumps readable with both integer and VFP state.

Risks/study notes: layout mixes 32-bit and 64-bit/96-bit register groups; offset mistakes are easy. `PRSTATUS_REGSET_ITEMS` exposes `orig_r0` separately from the main GPR range.

## `sources/elfutils/backends/arm_init.c`
Purpose: registers ARM backend hooks for relocations, segment/section naming, machine flags, register/core-note/auxv support, object attributes, return-value ABI, ABI CFI, relocation target typing, symbol type naming, data markers, machine-flag naming, and live/sample register support. It also sets frame/perf metadata and masks off THUMB bit in function addresses.

Dependencies: `common-reloc.c`, `libebl_PERF_FLAGS.h`, and all ARM hook implementations. Integration role: main ARM backend assembly point.

Risks/study notes: `func_addr_mask = ~(GElf_Addr)1` is critical for THUMB-aware symbol/address handling. Hook coverage is relatively broad, so edits here can affect readelf, unwinding, and validation at once.

## `sources/elfutils/backends/arm_initreg.c`
Purpose: fetches live ARM register state via ptrace for both native `__arm__` and AArch64 compat-mode ARM tasks. It converts native register structs into a 16-entry DWARF register array.

Dependencies: Linux ptrace/user headers, with different paths for `__arm__` and `__aarch64__`. Integration role: live-process unwind/inspection seed for ARM targets.

Risks/study notes: the compat-mode path reads 32-bit ARM regs from an AArch64 `user_regs_struct` by reinterpret-casting to `uint32_t*`; that is ABI-sensitive. Unsupported platforms compile to a stub returning `false`.

## `sources/elfutils/backends/arm_initreg_sample.c`
Purpose: extracts ARM `sp`/`pc` from sampled registers and documents that the generic sample-to-DWARF population path is sufficient for ARM. Only `arm_sample_sp_pc()` is implemented.

Dependencies: generic sample helper and perf register mapping elsewhere. Integration role: perf-sample support with minimal architecture-specific code.

Risks/study notes: the heavy lifting is intentionally deferred to the generic implementation; the comment is the main design rationale. If perf register packing changes, this assumption may break silently.

## `sources/elfutils/backends/arm_machineflagname.c`
Purpose: pretty-printer for ARM ELF machine flags. It peels one recognized flag/name at a time from `*flagref`, handling EABI version tags plus version-specific ABI and endian/float flags.

Dependencies: ARM ELF flag macros and mutable `flagref` protocol used by callers. Integration role: user-facing `e_flags` decoding.

Risks/study notes: logic depends on both `orig` and the progressively-masked `*flagref`, so call pattern matters. Unknown EABI versions fall through to `NULL`, potentially leaving flags undecoded.

## `sources/elfutils/backends/arm_regs.c`
Purpose: maps ARM DWARF register numbers to symbolic names and metadata for core integer regs, FPA, status, and VFP `d0..d31`. It returns `320` when queried for the register-space upper bound.

Dependencies: string ops, DWARF type encodings, and ARM register numbering. Integration role: readelf/debugger register naming and backend metadata.

Risks/study notes: the function handles both legacy FPA aliases and later VFP numbering, which is easy to misread. `regno 13..15` synthesize `sp`, `lr`, `pc` by indexing short strings rather than explicit cases.

## `sources/elfutils/backends/arm_reloc.def`
Purpose: ARM relocation inventory with valid object-class masks. It covers classic, THUMB, TLS, GOT/PLT, and GNU extension relocations.

Dependencies: `common-reloc.c` macro consumer. Integration role: relocation naming and policy source for the ARM backend.

Risks/study notes: the file is very broad and includes oddities like `NONE` being valid in `ET_REL` “really is used in ET_REL on ARM.” Such comments encode compatibility assumptions worth preserving.

## `sources/elfutils/backends/arm_retval.c`
Purpose: computes ARM EABI return-value locations. Scalars up to 16 bytes use `r0..r3` pieces, while larger or aggregate returns use a hidden-address convention via `DW_OP_breg0`.

Dependencies: libdw DIE inspection and predefined register-piece DWARF ops. Integration role: ABI-accurate return-value recovery for ARM functions.

Risks/study notes: this implementation is intentionally simpler than AArch64; it does not model VFP return conventions here. Arrays/structs of size `<= 4` are special-cased back into integer-register returns.

## `sources/elfutils/backends/arm_symbol.c`
Purpose: ARM ELF helpers for segment/section naming, machine-flag validation, simple reloc typing, relocation-target checking, ARM-specific symbol type naming, and `$d` data-marker recognition. It centralizes many ELF-format rules that are not generic.

Dependencies: ELF constants, `startswith`, and backend hooks. Integration role: improves correctness and human-readable output for ARM objects.

Risks/study notes: `arm_machine_flag_check()` explicitly whitelists all valid known flag bits; new ABI bits require code updates. `arm_check_reloc_target_type()` only blesses `SHT_ARM_EXIDX`, which is a targeted rule.

## `sources/elfutils/backends/bpf_init.c`
Purpose: initializes the BPF backend with relocation handling, register info, disassembly, and simple reloc typing. It disables common-reloc generation of `COPY` and `RELATIVE` predicates because BPF does not use them.

Dependencies: `common-reloc.c`, BPF register/disasm hooks, and `R_BPF_*` reloc definitions. Integration role: minimal EBL backend for BPF ELF objects.

Risks/study notes: lack of unwind/core-note hooks reflects BPF’s narrower use case. The `NO_RELATIVE_RELOC`/`NO_COPY_RELOC` defines are the key specialization here.

## `sources/elfutils/backends/bpf_regs.c`
Purpose: names BPF DWARF registers as `r0`..`rN-1` with uniform 64-bit signed integer metadata. `name == NULL` returns `MAX_BPF_REG`.

Dependencies: `bpf.h` for register-count constant and libebl hook API. Integration role: register naming for BPF ELF/DWARF consumers.

Risks/study notes: output length relies on `snprintf`; unlike many other backends, it returns the raw printed length rather than including the NUL byte. Register typing is intentionally simple and may not encode special BPF semantic roles.

## `sources/elfutils/backends/bpf_reloc.def`
Purpose: tiny relocation table for BPF (`NONE`, `64_64`, `64_32`) with usage masks. Consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: source of relocation naming and validation for BPF objects.

Risks/study notes: coverage is intentionally minimal; any new BPF relocation support starts here.

## `sources/elfutils/backends/bpf_symbol.c`
Purpose: maps BPF simple relocation types to ELF scalar types (`XWORD` and `WORD`). It is the backend’s only symbol-side specialization in this subset.

Dependencies: ELF relocation constants and hook API. Integration role: lets generic consumers know the payload size/type of relocations they can patch/read.

Risks/study notes: only two relocations are recognized as simple; everything else falls back to `ELF_T_NUM`.

## `sources/elfutils/backends/common-reloc.c`
Purpose: shared code generator for backend relocation support. Using `BACKEND`, `RELOC_PREFIX`, and the included `*.def` file, it builds PIC-friendly relocation-name tables, validity masks, per-ELF-type use checks, and optional predicates for `NONE`, `COPY`, and `RELATIVE`.

Dependencies: heavy macro metaprogramming with backend-provided defines and `libebl_CPU.h`; runtime dependence on `gelf_getehdr()`. Integration role: central abstraction that prevents each backend from reimplementing reloc-name/validation boilerplate.

Risks/study notes: this file is extremely sensitive to macro context and included order. `EBLHOOK(reloc_valid_use)` indexes `reloc_valid[reloc]` after optional `RELOC_TYPE_ID` rewriting without an explicit bounds check, so correctness assumes callers already provide a valid reloc number.

## `sources/elfutils/backends/csky_attrs.c`
Purpose: recognizes a small set of C-SKY object attributes for vendor `"csky"`, mapping tags 4–7 to readable names. It does not interpret numeric values.

Dependencies: string compare and backend object-attribute hook API. Integration role: basic `.csky.attributes` decoding.

Risks/study notes: the file is intentionally sparse; callers should expect many unknown attributes. Comments/header misdescribe it as “ABI-specified defaults for DWARF CFI,” which is stale.

## `sources/elfutils/backends/csky_cfi.c`
Purpose: provides ABI-default DWARF CFI for C-SKY. It defines CFA from register 14, restores SP from CFA, marks selected callee-saved regs as same-value, and sets LR/register 15 as the return-address register.

Dependencies: DWARF CFA opcodes and backend hook conventions. Integration role: unwind fallback metadata for C-SKY code.

Risks/study notes: register-number choices are hardcoded and should be cross-checked with `csky_register_info()`. `data_alignment_factor = -4` encodes downward-growing stack semantics.

## `sources/elfutils/backends/csky_corenote.c`
Purpose: declares C-SKY Linux core-note layout for `NT_PRSTATUS` using a 36-register contiguous 32-bit block, then relies on `linux-core-note.c` for parsing. It also sets scalar type/alignment macros for the common note parser.

Dependencies: ELF note infrastructure and fixed ABI register ordering. Integration role: basic core-dump register decoding for C-SKY.

Risks/study notes: comments say “r0..r31” but count is 36, so some extra registers are implied by layout though not locally named. Precise mapping is delegated to consumers of the register numbers.

## `sources/elfutils/backends/csky_init.c`
Purpose: registers C-SKY hooks for relocations, ABI CFI, core notes, object attributes, machine flags, simple reloc typing, register info, section names, and live-register fetching. It sets `frame_nregs = 38`.

Dependencies: `common-reloc.c` and C-SKY hook implementations. Integration role: main backend bootstrap for C-SKY ELF support.

Risks/study notes: no perf-sample or unwind hooks are visible here, so live unwinding support is limited. `RELOC_PREFIX` uses `R_CKCORE_`, which is easy to miss if searching for `R_CSKY_*`.

## `sources/elfutils/backends/csky_initreg.c`
Purpose: obtains live C-SKY register state via `PTRACE_GETREGSET` and maps kernel `pt_regs` fields into a 38-slot DWARF register array, with a separate `setfunc(-1, ...)` call for PC. It handles general regs, LR/SP, TLS, HI/LO, and PC.

Dependencies: Linux C-SKY ptrace/procfs headers and backend `setfunc` contract. Integration role: seeds register state for live-process inspection on C-SKY.

Risks/study notes: the mapping is hand-written and non-contiguous; comments contain a typo (`r ~ r13`). The code calls `setfunc` for PC and then again for the full array including PC slot 32, so duplicate setting is deliberate or accidental and worth checking.

## `sources/elfutils/backends/csky_regs.c`
Purpose: maps C-SKY DWARF register numbers to names like `r0`, `sp`, `lr`, `tls`, `hi`, and `lo`. It reports a 38-register space when `name == NULL`.

Dependencies: string ops and backend hook API. Integration role: naming/typing metadata for C-SKY registers.

Risks/study notes: many reg numbers fall through to unnamed/unsupported despite `frame_nregs = 38`. There is no explicit name for PC in the switch even though initreg populates DWARF slot 32.

## `sources/elfutils/backends/csky_reloc.def`
Purpose: relocation inventory for C-SKY/CKCORE, including classic, GOT/PLT, HI/LO split, PC-relative, and TLS relocations. Consumed by `common-reloc.c`.

Dependencies: relocation macro expansion. Integration role: source of relocation naming/validation policy for the C-SKY backend.

Risks/study notes: usage masks vary between `REL`, `DYN`, and `EXEC|DYN`; they are policy-bearing, not just descriptive. The naming mix (`ADDR32`, `PCRELIMM8BY4`, `TLS_*`) mirrors toolchain ABI names closely.

## `sources/elfutils/backends/csky_symbol.c`
Purpose: C-SKY-specific helpers for simple reloc typing, machine-flag validation, and section-type naming. It accepts only `EF_CSKY_ABIV2` and names `SHT_CSKY_ATTRIBUTES`.

Dependencies: ELF constants and hook conventions. Integration role: basic ELF validation/output support for C-SKY.

Risks/study notes: `EF_CSKY_ABIV1` is explicitly rejected, which is a compatibility choice encoded in code. Reloc-simple typing only recognizes `R_CKCORE_ADDR32`.

## `sources/elfutils/backends/hexagon_init.c`
Purpose: minimal Hexagon backend initializer. It wires common relocation support plus machine-flag and simple reloc typing hooks.

Dependencies: `common-reloc.c` and Hexagon symbol helpers. Integration role: enables basic ELF relocation/flag interpretation for Hexagon.

Risks/study notes: no register, core-note, or unwind hooks are present here. Backend capability in this subset is limited to ELF-format interpretation.

## `sources/elfutils/backends/hexagon_reloc.def`
Purpose: Hexagon relocation inventory and valid-use masks. Includes many architecture-specific encoded relocations plus TLS/GOT/PLT families.

Dependencies: `common-reloc.c` macro expansion. Integration role: data source for relocation-name lookup and validation.

Risks/study notes: many entries are marked only `REL`, including `COPY/GLOB_DAT/JMP_SLOT/RELATIVE`, which is unusual and should be treated as intentional backend policy unless proven otherwise.

## `sources/elfutils/backends/hexagon_symbol.c`
Purpose: maps a few Hexagon simple relocation types to ELF scalar widths and validates machine flags against `EF_HEXAGON_TINY | EF_HEXAGON_MACH`. It is a compact ELF-format helper layer.

Dependencies: ELF constants and backend hook API. Integration role: adds width semantics and flag validation on top of relocation tables.

Risks/study notes: `reserved_flags` logic is simple mask rejection only; it does not semantically decode machine variants. Only 8/16/32 relocations are considered “simple.”

## `sources/elfutils/backends/i386_auxv.c`
Purpose: decodes i386 `AT_HWCAP` bits into a formatted list and aliases the same implementation to `x86_64_auxv_info`. This is shared x86 hardware-capability pretty-printing.

Dependencies: auxv hook API and GCC alias attribute. Integration role: human-readable auxv decoding for both 32-bit and 64-bit x86 backends.

Risks/study notes: the alias means x86_64 behavior is intentionally identical here. Bit-name strings include placeholders like `"10"` and `"20"` for reserved positions.

## `sources/elfutils/backends/i386_cfi.c`
Purpose: supplies ABI-default DWARF CFI for i386. It marks call-saved GPRs and segment registers as same-value, defines CFA from `%esp`, and sets `%eip` as the return-address register.

Dependencies: DWARF CFA opcodes and x86 DWARF register numbering. Integration role: fallback unwind metadata for i386 code.

Risks/study notes: segment registers are treated as call-saved “if ever used,” which is subtle ABI behavior. `data_alignment_factor = 4` matches upward offsets from CFA in this model.

## `sources/elfutils/backends/i386_corenote.c`
Purpose: rich i386 Linux core-note decoder with PRSTATUS layout, FP/x87 state, extended FP (`NT_PRXFPREG`), TLS note decoding, and inclusion of shared x86/linux note parsers. It maps GPRs, flags, segments, x87/MMX/SSE state, and TLS descriptor fields.

Dependencies: ELF note constants, `x86_corenote.c`, `linux-core-note.c`, and helper `tls_info()`. Integration role: comprehensive core-dump decoding for i386, including extra Linux note types.

Risks/study notes: this file is layout-dense and mixes multiple register spaces with padding. `tls_info()` accepts only descriptor sizes divisible by 16, so malformed or variant TLS notes will be ignored.

## `sources/elfutils/backends/i386_init.c`
Purpose: initializes the i386 backend with relocation handling, GOTPC checks, core-note parsing, debug-section filtering override, return-value ABI, register info, auxv, disassembly, ABI CFI, live/sample register support, perf register mapping, and unwind hooks. It sets `frame_nregs = 9`.

Dependencies: `common-reloc.c`, `libebl_PERF_FLAGS.h`, and various x86 helpers. Integration role: central registration point for i386 backend behavior.

Risks/study notes: the comment notes GCC’s higher DWARF register count but intentionally limits unwind core regs to 9. `generic_debugscn_p = eh->debugscn_p;` captures prior behavior before overriding, which is an integration subtlety.

## `sources/elfutils/backends/i386_initreg.c`
Purpose: fetches live i386 register state via `PTRACE_GETREGS`, supporting both native `__i386__` and x86_64 compat observation paths. It converts kernel register structs into a 9-entry DWARF array (`eax`..`eip`).

Dependencies: Linux ptrace/user headers and backend `setfunc`. Integration role: seeds live unwinding/inspection for i386 processes.

Risks/study notes: the x86_64 branch reads 64-bit host register fields but uses them as 32-bit i386 semantic values; this is specifically for compat-mode tracing. Unsupported builds compile to a stub returning `false`.

## `sources/elfutils/backends/i386_initreg_sample.c`
Purpose: handles perf-sample integration for i386. It provides `i386_sample_sp_pc()` and, when x86 support files are available, delegates perf register-mask mapping to shared `x86_sample_perf_regs_mapping()` from the included `x86_initreg_sample.c`.

Dependencies: Linux perf headers on x86, generic sample helpers, and shared x86 sample code. Integration role: sampled-register support for i386 unwinding.

Risks/study notes: behavior is compile-time gated by host architecture and Linux headers, not target architecture alone. The inline include of `x86_initreg_sample.c` is unusual and makes macro context important.

## `sources/elfutils/backends/i386_regs.c`
Purpose: maps i386 DWARF register numbers to names, sets, widths, and DWARF types across integer, x87, SSE, MMX, FPU-control, and segment registers. It returns `46` when asked for the register-space size.

Dependencies: string ops and DWARF encodings. Integration role: core register naming layer for readelf/debuggers/unwind metadata.

Risks/study notes: type assignment switches between signed, unsigned, float, and address depending on register role. Like several older backends, the function combines compact table-driven naming with many range cases, so off-by-one mistakes would be easy in maintenance.
