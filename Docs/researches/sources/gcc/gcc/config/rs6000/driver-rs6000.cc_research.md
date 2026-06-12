# Research: sources/gcc/gcc/config/rs6000/driver-rs6000.cc

## Purpose
This source file implements RS/6000-specific gcc driver support, mainly the logic behind `-mcpu=native`, `-mtune=native`, and assembler-native option selection across AIX, Darwin, FreeBSD, and Linux hosts.

## Important APIs/Data Structures
- `describe_cache(...)` formats cache parameters into `--param l1-cache-size=...`, `l1-cache-line-size=...`, and `l2-cache-size=...`.
- OS-specific cache and processor probes include `detect_caches_darwin`, `detect_processor_darwin`, `detect_caches_freebsd`, `detect_processor_freebsd`, `detect_caches_linux`, `detect_processor_linux`, `detect_caches_aix`, and `detect_processor_aix`.
- On Linux, `rs6000_supported_cpu_names[]` and `linux_cpu_translation_table` map `AT_PLATFORM` strings to GCC canonical CPU names.
- `elf_platform()` and `elf_dcachebsize()` inspect `/proc/self/auxv` for `AT_PLATFORM` and `AT_DCACHEBSIZE`.
- `struct asm_name` and `asm_names[]` map canonical CPU names to assembler switches for `-mcpu=native:asm`.
- `host_detect_local_cpu(int argc, const char **argv)` is the driver entry point used by `%:local_cpu_detect(...)` spec expansions.

## Control Flow
`host_detect_local_cpu` first classifies the request as `cpu`, `tune`, or `asm`. For non-assembler queries it optionally probes cache details, then detects the host CPU using OS-specific helpers. Linux detection reads `auxv`, validates or canonicalizes `AT_PLATFORM`, and emits a hard error if the kernel returns an unsupported CPU name. For assembler mode, the function scans `asm_names[]` and returns the matching assembler switch bundle; otherwise it returns a synthesized `-m<arg>=<cpu>` string plus cache params where available. There is also a non-GCC fallback implementation compiled when `GCC_VERSION` is unavailable.

## Dependencies
- GCC driver headers and utilities such as `concat`, diagnostics, `auto_vec`, and `candidates_list_and_hint`.
- OS APIs: `sysctl/sysctlbyname` on Darwin/FreeBSD, `_system_configuration` on AIX, and `/proc/self/auxv` with ELF aux vectors on Linux.
- `rs6000-cpus.def` for the canonical CPU list.
- Synchronization with `ASM_CPU_SPEC` in the target headers, explicitly noted in comments.

## Integration Points
The gcc driver invokes `host_detect_local_cpu` through target spec functions when expanding `-mcpu=native`, `-mtune=native`, or assembler-native substitutions. The file is therefore the runtime bridge between host hardware/OS introspection and target command-line rewriting.

## Risks
- The code depends on OS-specific probing interfaces that can change or be partially unavailable.
- The assembler mapping table must stay synchronized with header spec tables like `ASM_CPU_SPEC`; drift yields inconsistent `-mcpu=native` behavior.
- Linux `AT_PLATFORM` handling is intentionally strict, which is good for correctness but can break new CPUs until the canonical tables are updated.
- Cache probing is currently partially disabled in final output on Linux and FreeBSD, indicating incomplete platform support.

## Test/Build Signals
Strong signals are correct driver expansion for `-mcpu=native`/`-mtune=native`, stable CPU-name canonicalization across supported hosts, expected diagnostics for unknown Linux `AT_PLATFORM` values, and consistency between native CPU selection and assembler option emission.
