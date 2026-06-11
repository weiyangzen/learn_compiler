## `sources/llvm-project/clang/include/clang/Options/FlangOptions.td`

- **Purpose:** TableGen source defining Flang and `fc1` command-line options, including GNU Fortran compatibility flags, Flang-only driver flags, frontend-only debug/actions, and option visibility/grouping metadata used to generate the shared Clang/Flang option table.
- **Important symbols/configuration:**
  - `flang_ignored_w_Group` and `multiclass FlangIgnoredDiagOpt<string name>` define a reusable pattern for unsupported `-W...` flags that should be claimed and diagnosed instead of treated as unknown.
  - Large gfortran compatibility surface: `A_DASH`, `static_libgfortran`, many `Joined`/`Flag` options, and multiple `BooleanFFlag`/`OptInFC1FFlag`/`BoolOptionWithoutMarshalling` expansions.
  - Visibility partitions are central:
    - `Visibility<[FlangOption]>` for driver-visible Flang options.
    - `let Visibility = [FC1Option, FlangOption]` for options shared between driver and frontend.
    - `let Visibility = [FC1Option]` for frontend-only actions/debug switches.
  - ABI/codegen-relevant toggles include `fdefault_*`, `fdisable_*`, `flarge_sizes`, `fno_automatic`, `frepack-arrays`, `stack-arrays`, `safe-trampoline`, `unsafe-cray-pointers`, `fhermetic-module-files`, `ffast-real-mod`, `frealloc_lhs`, `fcoarray`, and `fdo-concurrent-to-openmp=`.
  - Module/preprocessing controls include `module_dir`, alias `-J`, `module_suffix`, `fintrinsic-modules-path`, `cpp`/`nocpp`, `fpreprocess-include-lines`, `fno_reformat`.
  - Frontend debug/action options expose parser/semantic/FIR inspection paths: `fdebug_*`, `emit_fir`, `emit_hlfir`, `test_io`, `fget_definition`.
- **Dependencies:** Relies on TableGen classes/macros defined elsewhere such as `OptionGroup`, `Flag`, `Joined`, `Separate`, `Alias`, `BooleanFFlag`, `OptInFC1FFlag`, `OptOutFC1FFlag`, `BoolOptionWithoutMarshalling`, and shared option groups like `f_Group`, `gfortran_Group`, `Link_Group`, `Action_Group`, `Preprocessor_Group`, `CompileOnly_Group`, `W_Group`.
- **Integration role:** This is a schema/input file for generated option IDs/help/visibility metadata consumed by the Clang/Flang driver stack; the option names here must match downstream parsing, diagnostics, and codegen behavior.
- **Risks:**
  - Unsupported `-W...` flags are intentionally accepted with warning behavior; this preserves compatibility but can hide user assumptions if diagnostics are weak.
  - `BoolOptionWithoutMarshalling` means parsing metadata exists without automatic semantic wiring here; downstream consumers must explicitly read these flags.
  - Several options affect semantics, memory layout, stack/heap behavior, aliasing, or runtime linkage; mismatches between documented behavior and implementation would be high impact.
  - Aliases like `ffixed_line_length_VALUE` and `J -> module_dir` add compatibility but complicate audit of the canonical option path.
- **Study notes:** Read this alongside generated `Options.inc` usage and Flang driver/frontend argument consumers to see which options are fully implemented versus accepted for compatibility only.

## `sources/llvm-project/clang/include/clang/Options/OptionUtils.h`

- **Purpose:** Declares shared helper APIs for parsing option values and locating compiler resource directories.
- **Important symbols/configuration:**
  - `getLastArgIntValue(...)` and `getLastArgUInt64Value(...)` fetch the last occurrence of an option and parse it numerically, with optional diagnostics and configurable numeric base.
  - Inline overloads accept `DiagnosticsEngine &` and forward to pointer-based forms, simplifying call sites.
  - `parseMPreferVectorWidthOption(...)` and `parseMRecipOption(...)` validate specialized option syntaxes and return a `StringRef` only when well-formed.
  - `GetResourcesPath(StringRef BinaryPath)` and `GetResourcesPath(const char *Argv0, void *MainAddr)` abstract builtin resource/header path discovery.
- **Dependencies:** Uses `clang::DiagnosticsEngine`, LLVM `StringRef`, `llvm::opt::ArgList`, and `llvm::opt::OptSpecifier`. The header is declaration-only; implementations live elsewhere.
- **Integration role:** Centralizes repetitive argument parsing and resource-path logic so drivers/frontends can share consistent behavior and diagnostics.
- **Risks:**
  - “Last argument wins” semantics are encoded in the API shape; callers must know this is intentional when multiple flags appear.
  - Returning plain integral values plus optional diagnostics can blur error/default cases if callers ignore emitted errors.
  - `StringRef` return values for parser helpers imply the referenced storage must remain valid via the underlying `ArgList`.
  - Resource-path discovery tied to executable path/address is environment-sensitive and can fail in unusual packaging/layout scenarios.
- **Study notes:** To understand exact failure behavior, inspect the `.cpp` implementations and the diagnostics emitted for malformed numeric or target-specific option values.

## `sources/llvm-project/clang/include/clang/Options/Options.h`

- **Purpose:** Declares Clang-specific option flag/visibility enums, generated option IDs, and access to the global driver option table.
- **Important symbols/configuration:**
  - `enum ClangFlags` defines driver-side metadata bits layered on top of LLVM option flags: `NoXarchOption`, `LinkerInput`, `NoArgumentUnused`, `Unsupported`, `LinkOption`, `Ignored`, `TargetSpecific`.
  - `enum ClangVisibility` defines which tools/frontends should see an option: `ClangOption`, `CLOption`, `CC1Option`, `CC1AsOption`, `FlangOption`, `FC1Option`, `DXCOption`.
  - `enum ID` is generated from `Options.inc` via `LLVM_MAKE_OPT_ID(...)`; `OPT_INVALID` is reserved and `LastOption` terminates the generated range.
  - `getDriverOptTable()` exposes the shared `llvm::opt::OptTable` used by argument parsing.
- **Dependencies:** Depends on LLVM option infrastructure (`llvm/Option/OptTable.h`, `llvm/Option/Option.h`) and the generated `clang/Options/Options.inc`.
- **Integration role:** This is the typed bridge between TableGen-generated option definitions and C++ driver/frontend code. Other sources use these enums/IDs to classify, parse, and dispatch options.
- **Risks:**
  - Bit assignments in `ClangFlags` and `ClangVisibility` must remain non-overlapping with LLVM-reserved bits and internally consistent across generated/handwritten code.
  - Because IDs come from generated include order, stability depends on the option generation pipeline; consumers should not hardcode numeric IDs.
  - The aliasing of `ClangOption = llvm::opt::DefaultVis` is convenient but easy to misunderstand when reading multi-driver TableGen files.
- **Study notes:** Pair this with `FlangOptions.td` and generated `Options.inc` to trace how textual option definitions become concrete `OPT_*` IDs and visibility/flag masks in parser code.
