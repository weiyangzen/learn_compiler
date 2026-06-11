## `sources/llvm-project/llvm/lib/ExecutionEngine/PerfJITEvents/PerfJITEventListener.cpp`
Purpose: implements a `JITEventListener` that emits Linux `jitdump` records so `perf` can attribute samples to JITted functions, including source line mappings.

Important symbols/configuration:
- `PerfJITEventListener` owns process-global jitdump state: `Pid`, `JitPath`, `DumpFd`, `Dumpstream`, `Mutex`, `MarkerAddr`, `SuccessfullyInitialized`, `CodeGeneration`.
- `LLVMPerfJitHeader`, `LLVMPerfJitRecordCodeLoad`, `LLVMPerfJitRecordDebugInfo`, `LLVMPerfJitDebugEntry` mirror the perf jitdump ABI.
- `perf_get_timestamp()` uses `CLOCK_MONOTONIC`; constructor bails out if unsupported.
- `InitDebuggingDir()` honors `JITDUMPDIR`, otherwise writes under `~/.debug/jit/llvm-IR-jit-<date>...`.
- `OpenMarker()` mmaps the dump file with `PROT_EXEC`; this is the perf discovery mechanism.

Dependencies/integration:
- Pulls debug line info from `DWARFContext::create(DebugObj)` and `LoadedObjectInfo::getObjectForDebug`.
- Iterates functions via `computeSymbolSizes(DebugObj)`, `SymbolRef`, and emits debug records before code-load records per jitdump spec.
- Exported through `JITEventListener::createPerfJITEventListener()` and C API `LLVMCreatePerfJITEventListener`.

Risks:
- Linux/procfs/perf specific: relies on `/proc/self/exe`, `mmap`, `clock_gettime`, and perf’s marker semantics.
- `NotifyCode` writes machine code bytes by treating `CodeAddr` as a host pointer; this assumes in-process executable memory.
- `NotifyDebug` adds a hardcoded `0x40` ELF-header adjustment for perf’s reconstructed image; fragile if assumptions change.
- `notifyFreeingObject` is intentionally empty, so unload visibility depends on `munmap` behavior outside this file.

Study notes:
- Good entry point for understanding LLVM’s perf integration contract.
- The mutex is mostly about serialized file writes and tsan-friendly teardown, not higher-level listener lifecycle management.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/CMakeLists.txt`
Purpose: declares the `LLVMRuntimeDyld` component library and its compilation units.

Important symbols/configuration:
- Sources include core loader pieces: `RuntimeDyld.cpp`, format backends (`COFF`, `ELF`, `MachO`), memory manager, checker, symbol utilities, and MIPS target specialization.
- `DEPENDS intrinsics_gen` indicates generated intrinsics are required at build time.
- `LINK_COMPONENTS` ties this library to `Core`, `MC`, `Object`, `Support`, and `TargetParser`.

Dependencies/integration:
- This is the build-level aggregation point for the RuntimeDyld subsystem.
- Confirms RuntimeDyld is layered on LLVM object parsing and MC infrastructure rather than being standalone.

Risks:
- Target coverage is explicit here; adding backend code without updating this list would silently exclude it from the library.
- Only `Targets/RuntimeDyldELFMips.cpp` is listed from `Targets/`, so other target-specific support seen elsewhere must come from additional translation units outside this manifest or headers.

Study notes:
- Useful map of the subsystem’s major implementation files and compile-time dependencies.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/JITSymbol.cpp`
Purpose: implements symbol-flag derivation utilities and legacy resolver behavior for RuntimeDyld/JIT APIs.

Important symbols/configuration:
- `JITSymbolFlags::fromGlobalValue`, `fromSummary`, `fromObjectSymbol` translate IR/module-summary/object symbol properties into JIT-facing flags (`Weak`, `Common`, `Exported`, `Callable`).
- `ARMJITSymbolFlags::fromObjectSymbol` derives the ARM `Thumb` bit from object flags.
- `LegacyJITSymbolResolver::lookup` tries `findSymbolInLogicalDylib` first, then `findSymbol`.
- `getResponsibilitySet` decides which weak/common symbols this object must define.

Dependencies/integration:
- Depends on IR classes (`Function`, `GlobalAlias`, `GlobalValue`, summaries) and object-layer `SymbolRef`.
- `fromObjectSymbol` is consumed by `RuntimeDyldImpl::getJITSymbolFlags`.
- Resolver helpers bridge old synchronous symbol lookup APIs into RuntimeDyld’s callback-based resolver interface.

Risks:
- `fromGlobalValue` assumes named globals; anonymous values assert.
- `ARMJITSymbolFlags::fromObjectSymbol` fatal-errors on `getFlags()` failure instead of returning `Error`.
- The exported/non-exported decision includes target `DataLayout` linker-private prefix handling; easy to miss when debugging visibility.

Study notes:
- This file is the policy layer for symbol strength/export/callability classification across IR and object worlds.
- The “responsibility set” logic is central to how weak/common definitions are de-duplicated during load.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RTDyldMemoryManager.cpp`
Purpose: provides base memory-manager behavior for MCJIT/RuntimeDyld, especially EH-frame registration and in-process symbol resolution.

Important symbols/configuration:
- Fallback shims for `__register_frame` / `__deregister_frame` dynamically probe runtime libraries when compile-time support is absent.
- `registerEHFramesInProcess` / `deregisterEHFramesInProcess` differ between libunwind/Apple-style per-FDE handling and libgcc/Linux whole-section handling.
- `getSymbolAddressInProcess` hardcodes platform quirks:
  - glibc nonshared symbols like `stat`, `fstat`, `atexit`, `mknod`
  - `__morestack` on glibc x86
  - ARM `__aeabi_*` math helpers on Android/Bionic
  - `__main` redirected to `jit_noop`

Dependencies/integration:
- Uses `sys::DynamicLibrary` for symbol lookup and runtime probing.
- `registerEHFrames` stores frame ranges in `EHFrames`; `deregisterEHFrames` unwinds them later.
- `getPointerToNamedFunction` wraps `getSymbolAddress` and optionally fatal-errors on missing symbols.

Risks:
- Heavily platform-conditional behavior; portability/debugging depends on preprocessor branches.
- In-process resolution assumes host==target; remote JITs must override.
- Several failure paths use `report_fatal_error`, so unresolved externals can terminate the host.

Study notes:
- This is where RuntimeDyld stops being object-format logic and starts depending on host runtime/linker behavior.
- The glibc and TLS/exception handling comments explain historical integration hacks worth preserving.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyld.cpp`
Purpose: implements the object-format-agnostic RuntimeDyld core: section loading orchestration, symbol table construction, relocation scheduling, memory sizing, async finalization, and public façade methods.

Important symbols/configuration:
- `RuntimeDyldImpl::loadObjectImpl` is the main pipeline:
  - capture arch/endian/MIPS ABI
  - reserve allocation space if needed
  - compute weak/common symbol responsibility
  - parse symbols into `GlobalSymbolTable`
  - allocate common symbols
  - parse relocations per section, building stubs when backends request them
  - optionally process non-required sections
  - call `finalizeLoad`
- `computeTotalAllocSize` classifies sections into code/RO/RW/TLS and accounts for padding, stubs, `.eh_frame`, GOT, common symbols, and a 64-byte IFunc resolver reserve.
- `resolveExternalSymbols` loops until all unresolved external relocations are satisfied, using `JITSymbolResolver::lookup`.
- `finalizeAsync` performs async resolution, local relocation application, EH-frame registration, and memory finalization.
- Public `RuntimeDyld` lazily instantiates a single backend (`ELF`, `MachO`, `COFF`) based on the first object loaded.

Dependencies/integration:
- Relies on `RuntimeDyldCOFF/ELF/MachO` subclasses for object-format and arch-specific relocation details.
- Uses `RuntimeDyld::MemoryManager` for allocation and permission finalization.
- Exposes ORC bridge entrypoint `jitLinkForORC`.

Risks:
- `RuntimeDyld` comment notes a design hazard: one memory manager may be shared across multiple backend impl instances, which can interact badly with page permissions.
- Many error paths still convert to strings or fatal errors; error handling is partly transitional.
- Backend choice is sticky after first load; incompatible subsequent objects fatal-error.
- Stub reverse lookup for unnamed stubs linearly scans `GlobalSymbolTable`.

Study notes:
- Best file for understanding subsystem control flow.
- Key abstractions to track while reading backends: `SectionEntry`, `RelocationEntry`, `GlobalSymbolTable`, `ExternalSymbolRelocations`, `ProcessAllSections`.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCOFF.cpp`
Purpose: implements COFF-specific RuntimeDyld entrypoints plus DLL-import stub allocation.

Important symbols/configuration:
- `LoadedCOFFObjectInfo` currently returns an empty `OwningBinary<ObjectFile>` from `getObjectForDebug`; unlike ELF, there is no debug-object reconstruction here.
- `RuntimeDyldCOFF::create` dispatches to target-specialized subclasses for `x86`, `thumb`, `x86_64`, `aarch64`.
- `getSymbolOffset` uses `cantFail(Sym.getValue())`, reflecting COFF relocatable semantics where symbol “value” is already an offset.
- `getDLLImportOffset` allocates aligned pointer-sized import entries in the section stub area and adds a relocation against the real imported symbol.
- `relocationNeedsDLLImportStub` recognizes targets named with `__imp_`.

Dependencies/integration:
- Sits on top of the common `loadObjectImpl` flow from `RuntimeDyldImpl`.
- Uses `RuntimeDyldCOFF.h` helpers like `PointerSize`, `PointerReloc`, and import prefix policy.
- Target-specific subclasses in `Targets/` own actual relocation semantics.

Risks:
- Debug object support is effectively absent in this file.
- DLL import handling relies on naming convention `__imp_`; malformed/mismatched names skip this path.
- `cantFail` in `getSymbolOffset` assumes COFF symbol values are always obtainable.

Study notes:
- This file is intentionally thin; most interesting COFF behavior is delegated to target backends and the common loader.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCOFF.h`
Purpose: declares the common COFF backend base class shared by target-specific COFF loaders.

Important symbols/configuration:
- `RuntimeDyldCOFF` inherits `RuntimeDyldImpl`.
- Constructor captures `PointerSize` and `PointerReloc`; these parameterize DLL import/GOT-like entry creation.
- `getImportSymbolPrefix()` hardcodes `__imp_`.
- `sizeAfterAddingDLLImportStub` aligns the current size to pointer size and appends one pointer-sized entry.

Dependencies/integration:
- Target-specific subclasses created in `RuntimeDyldCOFF::create` use this base for shared import-stub logic.
- Works with `StubMap`, `RelocationRef`, and common symbol/section machinery from `RuntimeDyldImpl`.

Risks:
- Only 4-byte and 8-byte pointer sizes are accepted.
- The import-symbol prefix policy is centralized here; cross-toolchain COFF quirks would need adjustment in this layer.

Study notes:
- Read this header before COFF target backends; it explains the shared import-entry model and ctor invariants.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldChecker.cpp`
Purpose: implements the RuntimeDyld test/checker expression engine plus target-aware instruction decoding helpers.

Important symbols/configuration:
- `RuntimeDyldCheckerExprEval` parses and evaluates a small expression language:
  - equality assertions `LHS = RHS`
  - binary ops `+`, `-`, `&`, `|`, `<<`, `>>`
  - dereference `*{size}<expr>`
  - bit slices `<expr>[high:low]`
  - builtins `decode_operand`, `next_pc`, `stub_addr`, `got_addr`, `section_addr`
- `ParseContext` distinguishes “inside load” (local linker memory) from remote target addresses.
- `TargetInfo` bundles MC disassembler/printer dependencies for decoding.
- `RuntimeDyldCheckerImpl::checkAllRulesInBuffer` scans prefixed rules from a `MemoryBuffer`, supporting line continuations with trailing `\`.

Dependencies/integration:
- Depends heavily on MC layer (`TargetRegistry`, `MCDisassembler`, `MCInstPrinter`, etc.) to inspect encoded instructions.
- Uses callback-style symbol/section/stub/GOT queries provided by `RuntimeDyldCheckerImpl`.
- `getTripleForSymbol` switches ARM/thumb decoding based on target flags.

Risks:
- Expression parsing is hand-rolled and intentionally minimal; malformed input produces custom string errors rather than structured diagnostics.
- `evalSliceExpr` computes masks with shifts that assume sane bit ranges.
- Decoder setup failures are printed to `errs()` and treated as evaluation failure.

Study notes:
- This is test infrastructure, but it exposes the assumptions RuntimeDyld tests make about symbol visibility, local-vs-remote addresses, and architecture-specific encodings.
- The builtin functions are the most useful map for understanding what relocation properties the test suite can assert.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldCheckerImpl.h`
Purpose: declares the internal checker implementation API and the callback contract used by the expression evaluator.

Important symbols/configuration:
- `TargetFlagsType = uint8_t` carries target-specific symbol metadata into checker logic.
- Constructor requires five callbacks:
  - symbol validity
  - symbol info
  - section info
  - stub info
  - GOT info
- Private helpers expose local/remote symbol addresses, raw memory reads, symbol contents, target triple adjustment, and section/stub/GOT address lookup.

Dependencies/integration:
- Includes `RuntimeDyldImpl.h`, so checker code can work with RuntimeDyld section/symbol abstractions.
- `RuntimeDyldCheckerExprEval` is a friend and directly consumes this API.

Risks:
- Header declares `lookup` and `getSectionLoadAddress` but this subset does not show implementations; readers should not assume they are active unless found elsewhere.
- Callback-heavy design means correctness depends on caller-provided metadata more than on internal state.

Study notes:
- This header is the clean summary of what the checker needs from a loaded object environment.

## `sources/llvm-project/llvm/lib/ExecutionEngine/RuntimeDyld/RuntimeDyldELF.cpp`
Purpose: implements ELF-specific loading, debug-object reconstruction, relocation parsing/application, GOT/stub/IFunc handling, ABI quirks, and EH-frame registration for RuntimeDyld.

Important symbols/configuration:
- `DyldELFObject` is a mutable ELF wrapper used to synthesize debug objects whose section/symbol addresses match loaded addresses.
- `LoadedELFObjectInfo::getObjectForDebug` returns a copied-and-patched ELF object for DWARF consumers.
- `RuntimeDyldELF` tracks ELF-specific state: GOT section/allocation (`GOTSectionID`, `CurrentGOTIndex`, `GOTOffsetMap`), pending relocations, unregistered `.eh_frame` sections, MIPS ABI flags, and IFunc stub state.
- Large set of relocation resolvers by architecture: x86/x86_64, AArch64, ARM, LoongArch64, PPC32/64, SystemZ, BPF, RISCV, MIPS.
- `processRelocationRef` is the ELF relocation dispatcher; it decides when to:
  - emit simple relocations
  - materialize stubs for branch range/external calls
  - allocate GOT entries
  - rewrite/optimize TLS sequences on x86_64
  - pair pending MIPS/RISCV relocations
  - special-case PPC64 TOC/OPD semantics
- `finalizeLoad` allocates deferred sections like IFunc stubs and `.got`, records `.eh_frame`, checks unresolved MIPS HI/LO pairing, then resets transient GOT state.
- `createIFuncResolver` / `createIFuncStub` currently only support x86_64.

Dependencies/integration:
- Extends the common machinery in `RuntimeDyldImpl`.
- Depends on `ELFObjectFileBase`, `ELF` constants, endian helpers, and target triples.
- Interacts with `RTDyldMemoryManager` for code/data/TLS allocations and EH-frame registration.
- Supplies debug objects consumed by `PerfJITEventListener` and potentially other DWARF users.

Risks:
- Extremely architecture- and ABI-sensitive; many paths use `report_fatal_error` or `llvm_unreachable` for unsupported relocation cases.
- Some optimizations patch instruction bytes in place based on exact code-sequence matching, especially x86_64 TLS transforms.
- GOT/IFunc sections are created lazily and depend on correct deferred-finalization ordering.
- MIPS and RISCV pending-relocation matching is stateful; mismatches surface late in `finalizeLoad` or at resolution time.
- Branch-stub decisions sometimes depend on conservative assumptions before final load addresses are known.

Study notes:
- This is the densest implementation file in the subset and the backend-specific heart of RuntimeDyld.
- A productive reading strategy is:
  1. `loadObject` / `processRelocationRef`
  2. GOT/stub helpers
  3. per-arch `resolve*Relocation`
  4. `finalizeLoad`
- The file also shows the old MCJIT linker’s breadth of target support and why newer linkers aim to replace this complexity.
