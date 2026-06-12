# Research: sources/cmake/Source/kwsys/SystemInformation.cxx

## Purpose

This file implements the `kwsys::SystemInformation` backend used by CMake's KWSys portability layer to collect CPU, memory, operating system, process, and stack-trace information across many platforms. The public `SystemInformation` class is mostly a thin facade; the substantive behavior lives in `SystemInformationImplementation`, which caches probed values and exposes a uniform API over Windows, Linux, Apple platforms, BSDs, Solaris, QNX, Haiku, HP-UX, AIX, and generic `sysconf`/`uname` fallbacks.

## Important APIs and Data Structures

- `SystemInformationImplementation`
  - Central stateful implementation object allocated by `SystemInformation`.
  - Stores probed results for CPU identity, feature flags, memory totals/availability, OS strings, hostname, and bitness.
  - Exposes orchestration entrypoints `RunCPUCheck()`, `RunOSCheck()`, and `RunMemoryCheck()`.
- CPU-related structs
  - `ID`: CPU type/family/model/revision plus vendor, serial number, processor name, and model name.
  - `CPUPowerManagement`: flags for voltage/frequency/thermal capabilities.
  - `CPUExtendedFeatures`: extra feature flags plus SMT/logical-processor metadata and APIC ID.
  - `CPUFeatures`: primary feature flags (`HasFPU`, `HasSSE`, `HasSSE2`, etc.), cache sizes, clock speed, and nested extended features.
- Manufacturer model
  - `Manufacturer` enum and `FindManufacturer()` map vendor strings such as `GenuineIntel`, `AuthenticAMD`, `HygonGenuine`, and `Apple` to normalized internal identifiers.
- Helper utilities
  - `call_cpuid(...)` wraps x86 CPUID access through intrinsics or inline assembly when available.
  - `LoadLines`, `NameValue`, `GetFieldsFromFile`, and `GetFieldsFromCommand` provide lightweight parsing helpers for `/proc` files and shell command output.
  - `RunProcess(...)` shells out through `kwsysProcess` for platform tools such as `kstat`, `sw_vers`, `pidin`, and `showmem`.
  - `GetProgramStack(...)` and `SetStackTraceOnError(...)` provide stack trace capture and signal-handler installation.

## Control Flow

- Construction initializes all cached fields to zero or empty strings and seeds `OSIs64Bit` from pointer size.
- `SystemInformation` public methods mostly forward directly to `SystemInformationImplementation`.
- `RunCPUCheck()` dispatches by platform:
  - Windows: optionally uses CPUID, then retrieves identity, features, cache data, clock speed, extended features, serial number, and CPU counts.
  - Apple: uses `ParseSysCtl()`.
  - Solaris, Haiku, QNX, BSD, HP-UX: call dedicated platform query functions.
  - Linux/Cygwin: parse `/proc/cpuinfo` with `RetrieveInformationFromCpuInfoFile()`.
  - Fallback: `QueryProcessor()` uses `sysconf`.
- `RunMemoryCheck()` similarly dispatches by platform:
  - Apple `ParseSysCtl()`, Solaris/BSD/QNX/HP-UX/Windows/AIX dedicated probes, Linux `/proc/meminfo`, and generic `QueryMemoryBySysconf()` fallback.
- `RunOSCheck()` calls `QueryOSInformation()`, which uses Windows version APIs or `uname`, with Apple overriding release/version strings by invoking `sw_vers`.
- Linux CPU parsing flow in `RetrieveInformationFromCpuInfoFile()`:
  - Read full `/proc/cpuinfo`.
  - Count logical CPUs by repeated `processor` keys.
  - Derive physical CPU count from `physical id` and `cpu cores` when present.
  - Parse clock speed, family/model/stepping, vendor/model name, cache values, and selected flags.
  - Backfill counts to avoid zero or divide-by-zero states.
- Memory-limit flow:
  - `GetHostMemoryTotal()` reads total RAM from OS-specific sources.
  - `GetHostMemoryAvailable(env)` clamps host total with an optional environment-variable limit.
  - `GetProcMemoryAvailable(hostEnv, procEnv)` further clamps with optional process limit env vars and `getrlimit` values on Linux/Apple.
  - `GetHostMemoryUsed()` and `GetProcMemoryUsed()` read current usage using OS-specific APIs or `/proc`.
- Stack-trace flow:
  - Windows uses `dbghelp` + `CaptureStackBackTrace`.
  - Unix-like systems use `backtrace`, optional demangling/symbol lookup, and `sigaction`-installed handlers for fatal signals.

## Dependencies

- Internal KWSys headers
  - `kwsysPrivate.h`
  - `String.h`
  - `SystemInformation.hxx`
  - `Process.h`
- Standard library
  - Streams, strings, vectors, maps, sets, algorithms, assertions, and C stdlib/string headers.
- Platform APIs
  - Windows: `windows.h`, Winsock, optional `psapi.h`, `dbghelp.h`, `GlobalMemoryStatusEx`, `GetVersionExW`, `GetSystemTimes`, `CaptureStackBackTrace`.
  - POSIX/Unix: `uname`, `sysconf`, `getrlimit`, `getloadavg`, `sigaction`, `getpid`, sockets/name resolution APIs.
  - Apple: `sysctlbyname`, Mach host statistics, `sw_vers`, `vm_stat`.
  - Linux/Cygwin: `/proc/cpuinfo`, `/proc/meminfo`, `/proc/self/status`.
  - Solaris/QNX: external tools via `kwsysProcess` (`kstat`, `pidin`, `showmem`).

## Integration Points

- Primary outward integration is the public `kwsys::SystemInformation` API declared in `SystemInformation.hxx`; callers depend on this file for all returned data.
- `RunProcess(...)` depends on the KWSys process subsystem, so command-based probes share behavior with the broader process-execution abstraction in KWSys.
- Stack-trace support integrates with crash/error handling because `SetStackTraceOnError(...)` mutates process-wide signal handlers on Unix-like systems.
- Build-system configuration macros strongly shape behavior:
  - `KWSYS_SYS_HAS_PSAPI`, `KWSYS_SYSTEMINFORMATION_HAS_BACKTRACE`, `KWSYS_SYSTEMINFORMATION_HAS_CPP_DEMANGLE`, `KWSYS_CXX_HAS_RLIMIT64`, `KWSYS_SYS_HAS_IFADDRS_H`, and related macros gate major code paths.
- FQDN resolution integrates with network interface enumeration through `getifaddrs`/`getnameinfo` where available and falls back to hostname-only behavior elsewhere.

## Risks

- The file is highly platform-conditional and mixes many probing strategies in one translation unit, which makes change impact hard to reason about and easy to regress on rarely tested platforms.
- Windows OS version detection still relies on `GetVersionExW`, which is deprecated and historically sensitive to application manifests; reported versions can diverge from the true OS version.
- Linux CPU parsing is based on string matching in `/proc/cpuinfo`; non-x86 architectures and kernel format variations already require special cases and may still produce partial or misleading data.
- Several metrics have different semantic units or scopes depending on platform:
  - Cached memory fields are stored in MiB for the `RunMemoryCheck()` cache.
  - Host/process memory helper APIs use KiB.
  - Some platforms only populate totals, not availability or virtual-memory figures.
- Command-based probes (`sw_vers`, `kstat`, `pidin`, `showmem`, `ps`) depend on external tools being present and returning expected text formats.
- `SetStackTraceOnError(...)` changes global signal handlers and could interfere with embedding applications or concurrent subsystems that install their own handlers.
- FQDN lookup intentionally treats some lookup failures as non-fatal, so callers may get hostname-only output with a failure code rather than a hard error.

## Test/Build Signals

- Preprocessor coverage is the strongest build signal in this file: successful compilation depends on many platform feature macros and optional headers being configured correctly.
- The implementation contains explicit fallback paths instead of hard failures:
  - CPUID probing falls back to classical clock/cache/identity logic on Windows.
  - Generic `sysconf`/`uname` paths provide partial data when richer probes are unavailable.
  - Linux memory-used logic falls back from `MemAvailable` to `MemFree` + `Buffers` + `Cached`.
- Runtime error signaling is mostly by boolean returns, sentinel values (`-1`, `-2`, `-0.0`), and `std::cerr` diagnostics rather than structured error objects.
- There are no in-file tests; confidence depends on external KWSys/CMake test coverage, platform CI breadth, and whether target platforms exercise the relevant `#if` branches.
