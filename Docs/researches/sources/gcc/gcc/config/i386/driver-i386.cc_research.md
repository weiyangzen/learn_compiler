# Research: sources/gcc/gcc/config/i386/driver-i386.cc

## Purpose
Implements host-side CPU autodetection for the GCC driver's `-march=native` and `-mtune=native` handling on x86. It reads CPUID information, derives cache parameters, classifies the processor family/model/vendor, and returns a synthesized option string.

## Important APIs/Data Structures
- Public entry point `host_detect_local_cpu`
- Helper struct `cache_desc`
- Cache helpers `describe_cache`, `detect_l2_cache`, `detect_caches_amd`, `detect_caches_intel`, `detect_caches_cpuid2`, `detect_caches_cpuid4`
- Dependencies on `cpuid.h`, `cpu_indicator_init`, `get_intel_cpu`, `isa_names_table`

## Control Flow
`host_detect_local_cpu` validates its `arch|tune` and `32|64` arguments, initializes CPU feature data, optionally derives cache tuning parameters, classifies the CPU vendor/family/model into a `processor_type`, chooses a canonical CPU name, then appends per-feature `-m...` or `-mno-...` ISA options when operating in `arch` mode. Intel cache detection uses CPUID leaves 2 or 4; AMD cache detection uses extended leaves; feature-based fallbacks cover unknown newer CPUs.

## Dependencies
Depends on CPUID bit definitions from `cpuid.h`, common x86 CPU-model detection helpers from `common/config/i386`, GCC driver string utilities like `concat`, and diagnostics for removed ISA families such as Xeon Phi.

## Integration Points
The GCC driver invokes this code from spec expansion when resolving `%:local_cpu_detect(...)`. It connects runtime host probing to the user-facing native tuning/architecture flags and must stay synchronized with the backend's accepted CPU names and ISA option table.

## Risks
This file is highly time-sensitive: new CPUs require updated heuristics or fallbacks. Wrong feature-to-name mapping yields invalid or suboptimal `-march` strings. Cache detection code also contains legacy descriptor logic that is easy to bit-rot.

## Test/Build Signals
The strongest signals are unit/integration tests that feed known CPUID samples and verify resulting CPU names and option sets. Real-host smoke tests for `-march=native`/`-mtune=native` and driver diagnostics for removed ISAs are also important.
