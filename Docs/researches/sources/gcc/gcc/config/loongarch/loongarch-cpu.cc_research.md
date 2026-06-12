# Research: sources/gcc/gcc/config/loongarch/loongarch-cpu.cc

## Purpose
This file implements native CPU detection for LoongArch targets. It reads hardware `cpucfg` words when `-march=native` or `-mtune=native` is requested, interprets processor ID and feature bits, and patches the shared target-property tables with probed ISA, evolution, and cache data.

## Important APIs/data structures
- `static uint32_t cpucfg_cache[N_CPUCFG_WORDS]`: cached subset of hardware CPUCFG words.
- `read_cpucfg_word(int)`: inline assembly wrapper around the `cpucfg` instruction, compiled as a no-op on non-LoongArch hosts.
- `cache_cpucfg()`: populates `cpucfg_cache` for indices listed in `cpucfg_useful_idx`.
- `get_native_prid()` / `get_native_prid_str()`: expose the probed processor ID for diagnostics or external consumers.
- `fill_native_cpu_config(struct loongarch_target *tgt)`: main routine that interprets PRID, feature bits, and cache geometry.
- Shared mutable property tables from `loongarch-def.cc`, especially `loongarch_cpu_default_isa` and `loongarch_cpu_cache`.
- Evolution-feature mapping `cpucfg_map` from `loongarch-evolution.h`.

## Control flow
`fill_native_cpu_config()` exits immediately unless either `cpu_arch` or `cpu_tune` is `*_NATIVE`. If native detection is needed, it first calls `cache_cpucfg()`. It then decodes `cpucfg_cache[0]` to map PRID to known presets (`LA464`, `LA664`) and emits an `inform` diagnostic when only tuning is native but the PRID is unknown.

For `-march=native`, the function updates `tgt->cpu_arch`, obtains the corresponding preset entry from `loongarch_cpu_default_isa`, and fills or validates base ISA, FPU mode, and SIMD extension from CPUCFG words 1 and 2. Unknown base or FPU encodings trigger `fatal_error`. Mismatches between detected FPU state and PRID-derived presets emit warnings but still overwrite the preset with hardware values. SIMD decoding also handles the invalid “LASX without LSX” state by warning and disabling SIMD. ISA-evolution bits are accumulated by scanning `cpucfg_map`; if a known PRID preset promises more features than hardware reports, the code warns and retains only the detected hardware bitset.

For `-mtune=native`, the function updates `tgt->cpu_tune` and derives L1/L2 cache geometry from words 16-19, filling the mutable cache preset with probed line size and cache sizes in KiB.

## Dependencies
- LoongArch target model types from `loongarch-def.h`.
- Option and string constants from `loongarch-opts.h` and `loongarch-str.h`.
- Evolution metadata from `loongarch-evolution.h`.
- Diagnostics helpers from `diagnostic-core.h`.
- Shared property arrays defined in `loongarch-def.cc`.

## Integration points
- Called by LoongArch option/configuration logic when native architecture or tuning must be resolved.
- Mutates shared preset tables instead of returning a detached snapshot, so later backend consumers see the probed ISA and cache values through the normal preset lookups.
- Exposes PRID accessors declared in `loongarch-cpu.h` for any other target-side code that needs to surface native CPU identity.
- Depends on the generated evolution map so new ISA-evolution features can be surfaced from CPUCFG without redesigning the probing loop.

## Risks
- Hardware probing mutates global preset tables. In long-lived compiler processes or unusual reuse scenarios, stale native values could bleed into later decisions if the surrounding option logic is not careful.
- Only two PRIDs are recognized explicitly. Unknown processors degrade to partial native handling with warnings, so tuning quality may lag hardware generations.
- Several decoders assume CPUCFG field layouts directly. If hardware revisions or manuals change, wrong bit interpretation would silently misconfigure ISA or cache properties.
- `read_cpucfg_word()` compiles to zero on non-LoongArch hosts, so accidental native probing in an unsupported execution environment would produce meaningless defaults.

## Test/build signals
- The file is diagnostic-heavy: `inform`, `warning`, and `fatal_error` encode expected test signals for inconsistent PRID/feature combinations.
- Host execution coverage is inherently architecture-sensitive because actual `cpucfg` probing only works under `__loongarch__`; most non-native bootstrap coverage can only validate compilation and unknown-host fallbacks.
- Any tests that compare normalized `-march=native`/`-mtune=native` behavior depend on this module plus the option configuration layer that invokes it.
