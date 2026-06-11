## `sources/llvm-project/llvm/lib/Support/VirtualFileSystem.cpp`
- Purpose: implements LLVM’s VFS stack end to end: `Status`, `FileSystem` defaults, `RealFileSystem`, `OverlayFileSystem`, `InMemoryFileSystem`, `RedirectingFileSystem`, YAML overlay parsing/writing, recursive iterators, and tracing/debug printing.
- Important symbols/config: `RealFile`/`RealFileSystem` wrap `sys::fs`; `OverlayFileSystem` searches overlays in reverse insertion order and syncs CWD; in-memory nodes split into file/dir/hardlink/symlink with hash-derived `UniqueID`; `RedirectingFileSystem` supports `RedirectOnly`/`Fallthrough`/`Fallback`, `UseExternalNames`, `overlay-relative`, `root-relative`, and YAML `roots`.
- Dependencies/integration/risks/study notes: tightly coupled to `llvm::sys::fs`, `MemoryBuffer`, `path`, `YAMLParser`, and `IOSandbox`; many real-FS operations explicitly disable the sandbox; visible FIXME/risk areas include symlinks crossing file systems, complex path-style canonicalization, recursion/limits in symlink lookup, and YAML validity rules that reject duplicate/missing/unknown keys.

## `sources/llvm-project/llvm/lib/Support/VirtualOutputBackend.cpp`
- Purpose: defines the common `OutputBackend::createFile` entry point for output virtualization.
- Important symbols/config: validates `OutputConfig` before backend-specific creation; the visible hard failure is `CRLF` without text mode, reported as `OutputConfigError`; successful creation wraps the returned `OutputFileImpl` in an `OutputFile` with the normalized path.
- Dependencies/integration/risks/study notes: depends on `VirtualOutputError` and `SmallString`; integration point is “policy before backend implementation,” so subclasses only implement `createFileImpl`; study the config validation here before reading backend-specific code.

## `sources/llvm-project/llvm/lib/Support/VirtualOutputBackends.cpp`
- Purpose: implements concrete output backends: null sink, filtering proxy, mirroring proxy, and on-disk output with temp-file/atomic-write behavior.
- Important symbols/config: `makeNullOutputBackend`, `makeFilteringOutputBackend`, `makeMirroringOutputBackend`, `OnDiskOutputBackend::OutputSettings`, `applySettings`, `OnDiskOutputFile::{initializeFile,initializeStream,keep,discard}`; `OutputConfig` controls text/CRLF, append, atomic write, remove-on-signal, create-directories, and only-if-different.
- Dependencies/integration/risks/study notes: uses `sys::fs`, `IOSandbox`, `LockFileManager`, `MemoryBuffer`, `Process`, and signal cleanup; append mode serializes via file locks and atomic mode uses temp files plus rename/copy fallback; visible risks include complicated cleanup/error paths and a likely bug in `MirroringOutput` where `PreferredBufferSize` takes `std::max(F1->..., F1->...)`, ignoring `F2`.

## `sources/llvm-project/llvm/lib/Support/VirtualOutputConfig.cpp`
- Purpose: implements `OutputConfig` helpers for translating low-level open flags and printing config state.
- Important symbols/config: `setOpenFlags` maps `OF_Text`, `OF_CRLF`, and `OF_Append` into higher-level config bits; `print` emits only non-default flags using `VirtualOutputConfig.def`; `dump` and `operator<<` are thin wrappers.
- Dependencies/integration/risks/study notes: depends on `sys::fs::OpenFlags`, debug streams, and generated flag metadata; note that bare `OF_CRLF` is intentionally ignored unless text mode is also set.

## `sources/llvm-project/llvm/lib/Support/VirtualOutputError.cpp`
- Purpose: defines the error hierarchy and error category for output virtualization.
- Important symbols/config: anchor/`ID` definitions for `OutputError`, `OutputConfigError`, `TempFileOutputError`; `log()` formats path-aware messages; `output_category()` maps `OutputErrorCode` values like `invalid_config`, `not_closed`, and `has_open_proxy`.
- Dependencies/integration/risks/study notes: integrates with LLVM’s typed `Error`/`ECError` system; adding new `OutputErrorCode` values requires updating the `message()` switch or execution reaches `llvm_unreachable`.

## `sources/llvm-project/llvm/lib/Support/VirtualOutputFile.cpp`
- Purpose: implements `OutputFile` lifetime management and proxy-stream safety over `OutputFileImpl`.
- Important symbols/config: `TrackedProxy` enforces a single open proxy stream; `createProxy` rejects multiple proxies; `keep`, `discard`, and `destroy` guard close semantics and reset internal ownership state.
- Dependencies/integration/risks/study notes: depends on `raw_pwrite_stream_proxy` and `VirtualOutputError`; misuse is intentionally fatal in several paths (`already_closed`, `has_open_proxy`, `not_closed`), so this file is the key correctness guardrail for backend clients.

## `sources/llvm-project/llvm/lib/Support/Watchdog.cpp`
- Purpose: platform-selection shim for `Watchdog`.
- Important symbols/config: includes `Unix/Watchdog.inc` when `LLVM_ON_UNIX` and `Windows/Watchdog.inc` on `_WIN32`.
- Dependencies/integration/risks/study notes: no logic beyond compile-time dispatch; the integration role is to keep the public `Watchdog` implementation split into platform `.inc` files.

## `sources/llvm-project/llvm/lib/Support/Windows/COM.inc`
- Purpose: Windows-only COM initialization RAII support.
- Important symbols/config: `InitializeCOMRAII` builds `CoInitializeEx` flags from `COMThreadingMode` and `SpeedOverMemory`; destructor calls `CoUninitialize`.
- Dependencies/integration/risks/study notes: direct dependency on `<objbase.h>`; visible risk is that constructor ignores `CoInitializeEx`’s return value and destructor always uninitializes, so callers rely on COM’s own balancing rules.

## `sources/llvm-project/llvm/lib/Support/Windows/DynamicLibrary.inc`
- Purpose: Windows implementation of dynamic library loading and symbol lookup, including process-wide symbol search.
- Important symbols/config: `DynamicLibrary::HandleSet::{DLOpen,DLClose,DLSym}`, `GetProcessModules`, `DoSearch`, and `explicit_symbols.inc`; `DLSym` on the pseudo-process handle enumerates loaded modules and searches the executable first, then DLLs in reverse order.
- Dependencies/integration/risks/study notes: depends on Win32 loader APIs, UTF conversion, and `psapi`; behavior intentionally differs from POSIX for duplicate symbol resolution to better match Windows runtime-linker behavior, and explicit symbol hooks cover runtime/JIT cases where normal dynamic lookup is insufficient.

## `sources/llvm-project/llvm/lib/Support/Windows/Jobserver.inc`
- Purpose: Windows GNU-make jobserver client implemented with a named semaphore.
- Important symbols/config: `JobserverClientImpl` opens the semaphore from `JobserverConfig::Path`; `tryAcquire` returns one implicit slot first, then non-blocking semaphore tokens; `release` restores either the implicit slot flag or one semaphore count.
- Dependencies/integration/risks/study notes: uses Win32 semaphore APIs plus an atomic `HasImplicitSlot`; there is no blocking acquire here, and correctness depends on never double-releasing the implicit slot.

## `sources/llvm-project/llvm/lib/Support/Windows/Memory.inc`
- Purpose: Windows implementation of mapped-memory allocation/protection utilities for LLVM.
- Important symbols/config: `getWindowsProtectionFlags`, `getAllocationGranularity`, `enableProcessLargePages`, and `Memory::{allocateMappedMemory,releaseMappedMemory,protectMappedMemory,InvalidateInstructionCache}`.
- Dependencies/integration/risks/study notes: built on `VirtualAlloc`, `VirtualFree`, `VirtualProtect`, token privilege APIs, and instruction-cache flushing; integration role is low-level JIT/runtime memory management; visible risks are privilege-sensitive huge pages and recursive fallback when near-address or large-page allocation fails.

## `sources/llvm-project/llvm/lib/Support/Windows/Path.inc`
- Purpose: the main Windows `sys::fs`/`sys::path` implementation, covering path widening, long-path handling, status, links, deletion, rename, open/read, mmap, directory iteration, temp/home dirs, and UTF conversions.
- Important symbols/config: `widenPath`, long-path prefix helpers, `status`/`real_path`/`rename`/`remove`, `mapped_file_region`, directory iterator helpers, `openNativeFile*`, `is_local`, `readlink`, and `windows::{UTF8ToUTF16,UTF16ToUTF8}`.
- Dependencies/integration/risks/study notes: central dependency surface for higher layers like VFS and output backends; notable visible risks are Windows-specific retry/heuristic behavior (`rename` loops, `FlushFileBuffers` workaround, delete disposition on network files), reserved-name special cases, and complex long-path/reparse-point normalization logic.

## `sources/llvm-project/llvm/lib/Support/Windows/Process.inc`
- Purpose: Windows implementation of `Process` runtime helpers and related OS queries.
- Important symbols/config: process/page-size/time/malloc helpers, `PreventCoreFiles`, UTF-8 `GetEnv`, wildcard expansion and `GetCommandLineArguments`, console/color control, random-number generation, OS version detection, `ExitNoCleanup`, and secure system-module loading.
- Dependencies/integration/risks/study notes: built on Win32 console, environment, crypto, and version APIs plus LLVM command-line tokenization; visible limitations include filename-only wildcard expansion, global `UseANSI` state, and environment encoding ambiguity handled by using wide APIs.

## `sources/llvm-project/llvm/lib/Support/Windows/Program.inc`
- Purpose: Windows process-launch/program-lookup implementation.
- Important symbols/config: `findProgramByName`, `Execute`, `flattenWindowsCommandLine`, `Wait`, stdio mode switching, `writeFileWithEncoding`, and `commandLineFitsWithinSystemLimits`; `Execute` handles redirects, environment blocks, affinity, detaching, and optional job-object memory limits.
- Dependencies/integration/risks/study notes: depends on `CreateProcessW`, path/UTF helpers, filesystem checks, and Win32 job/process APIs; quoting and PATH/PATHEXT handling are critical integration points, and return-code normalization plus the 32k command-line heuristic are worth checking when debugging Windows-only launch issues.
