## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.1.xml`
- Purpose: libabigail-style ABI snapshot for `liblttng-ust-cyg-profile-fast.so.1`, documenting the exported ELF surface and the referenced C/header types used by the fast function-entry/exit profiling shim.
- Important symbols: only two exported functions are defined, `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`, from `lttng-ust-cyg-profile-fast.c`. The ABI also exposes provider metadata symbols such as `lttng_ust_tracepoint_lttng_ust_cyg_profile_fast___func_entry`, `...___func_exit`, `lttng_ust__probe_desc___lttng_ust_cyg_profile_fast`, and `lttng_ust_tracepoint_provider_lttng_ust_cyg_profile_fast`.
- Key configuration/types: the XML fixes 64-bit ELF/x86_64 layout and records exact layouts for `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_probe_desc`, `lttng_ust_event_desc`, `lttng_ust_tracepoint_class`, and tracepoint loader/destructor helper structs from `tracepoint.h`. `lttng_ust_type` enum values are also ABI-relevant.
- Dependencies: linked against `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, plus `librt`, `libdl`, `libnuma`, `libpthread`, `libc`, and the ELF loader.
- Integration role: this library is an interposition target for compiler-generated `-finstrument-functions` hooks, and routes those callbacks into LTTng UST tracepoints via the provider/header metadata referenced here.
- Risks: ABI compatibility depends on symbol names and exact struct layouts staying stable; changes to tracepoint metadata fields or provider symbol names would break ABI diffs and potentially external tooling. Because only the ABI view is present, runtime fast-path behavior cannot be verified here.
- Study notes: compared with the non-fast variant, the visible difference is mainly provider/header identity (`lttng_ust_cyg_profile_fast` and `lttng-ust-cyg-profile-fast.*`), not the exported hook signatures.

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.1.xml`
- Purpose: ABI corpus for `liblttng-ust-cyg-profile.so.1`, the standard cyg-profile instrumentation library.
- Important symbols: same exported hook surface as the fast variant, `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`, but backed by `lttng-ust-cyg-profile.c`. Provider metadata symbols are the non-fast names: `lttng_ust_tracepoint_lttng_ust_cyg_profile___func_entry`, `...___func_exit`, `lttng_ust__probe_desc___lttng_ust_cyg_profile`, and `lttng_ust_tracepoint_provider_lttng_ust_cyg_profile`.
- Key configuration/types: records the same x86_64 layouts for core LTTng UST tracepoint/event descriptor structs and helper structs from `tracepoint.h` / `ust-events.h`. The enum and pointer graph show that the hook ABI is tightly coupled to the tracepoint provider schema.
- Dependencies: same linked runtime set as the fast library: LTTng UST core/tracepoint/common plus libc-side support libraries.
- Integration role: provides the canonical `__cyg_profile_*` entry points for compiler instrumentation and bridges them into the `lttng_ust_cyg_profile` tracepoint provider declared in `lttng-ust-cyg-profile.h`.
- Risks: any rename of provider globals or alteration of event descriptor layouts changes the ABI snapshot. Since the prompt only shows the XML, the semantic difference from the fast implementation is not inspectable beyond symbol/header naming.
- Study notes: this file is useful as a baseline for ABI comparison against the fast variant; externally visible function signatures are identical, so consumers mainly distinguish them by soname and provider namespace.

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-dl.so.1.xml`
- Purpose: ABI snapshot for `liblttng-ust-dl.so.1`, an interposition library around dynamic-loader APIs that also carries LTTng tracepoint metadata.
- Important symbols: exports `dlopen(const char*, int)`, `dlmopen(Lmid_t, const char*, int)`, and `dlclose(void*)` as defined functions, indicating wrapper/interposition behavior. Tracepoint globals referenced from `ust_dl.h` include `...___dlopen`, `...___dlmopen`, `...___build_id`, `...___debug_link`, and `...___dlclose`.
- Key configuration/types: one `abi-instr` block describes wrapper signatures in `lttng-ust-dl.c`, another describes provider/event metadata from `ust_dl.c`, and a third surfaces logging globals from `src/common/logging.c` (`lttng_ust_log_level`, `lttng_ust_log_critical_action`). `Lmid_t` from `<dlfcn.h>` is part of the exported ABI for `dlmopen`.
- Dependencies: depends on the usual LTTng UST libraries and standard runtime libs including `libdl`; the ELF loader is also listed.
- Integration role: sits on the dynamic loading path, emits LTTng events about library loading/unloading and related debug/build-id metadata, and shares common logging state with the wider project.
- Risks: interposing loader functions is recursion-prone and sensitive to exact libc/libdl signatures; exposing `dlopen`/`dlmopen`/`dlclose` means ABI drift against glibc declarations is high impact. The presence of separate metadata and logging blocks also means non-wrapper globals participate in ABI review.
- Study notes: the tracepoint names imply richer event coverage than just open/close, specifically build-id and debug-link reporting, but only the ABI surface is visible here, not the extraction logic.

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-fd.so.1.xml`
- Purpose: ABI corpus for `liblttng-ust-fd.so.1`, which interposes file-descriptor and `FILE*` close operations.
- Important symbols: exports `close(int)` and `fclose(FILE*)` as defined functions from `lttng-ust-fd.c`. A second ABI block exposes common logging globals `lttng_ust_log_level` and `lttng_ust_log_critical_action`.
- Key configuration/types: the XML captures glibc `FILE` / `_IO_FILE` layout in detail because `fclose` is part of the ABI surface. That makes libc struct compatibility directly relevant to this snapshot.
- Dependencies: depends on `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, `librt`, `libdl`, `libnuma`, `libpthread`, and `libc`.
- Integration role: likely observes or traces descriptor and stream teardown by wrapping the standard close APIs; the ABI view confirms that the library participates at libc boundary points rather than only via internal helper calls.
- Risks: exporting `close` and `fclose` makes this library very sensitive to interposition ordering and libc ABI details. The embedded `_IO_FILE` layout is platform/libc-specific, so ABI comparison across libc versions may be noisy or fragile.
- Study notes: unlike the `dl` library, this XML does not surface any LTTng tracepoint provider globals in the visible excerpt; the public ABI is dominated by the two close wrappers and shared logging state.

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-fork.so.1.xml`
- Purpose: ABI snapshot for `liblttng-ust-fork.so.1`, an interposition layer around process creation, namespace, and credential-changing libc calls.
- Important symbols: exports wrappers for `fork`, `daemon`, `clone`, `setns`, `unshare`, `setuid`, `setgid`, `seteuid`, `setegid`, `setreuid`, `setregid`, `setresuid`, and `setresgid`, all defined from `ustfork.c`.
- Key configuration/types: ABI-relevant scalar types are mostly libc typedefs `pid_t`, `uid_t`, and `gid_t`, plus the callback type for `clone(int (*)(void *), void *, int, void *, ...)`. This file is mostly about function signatures rather than complex project-owned structs.
- Dependencies: depends on LTTng UST core/tracepoint/common and standard runtime libraries, but this excerpt shows no extra project-global variables or tracepoint descriptor structs.
- Integration role: the library sits on high-risk process/state transition APIs, presumably to keep tracing behavior coherent across forks, daemonization, namespace transitions, and UID/GID changes.
- Risks: these wrappers are semantically delicate because they intercept process-control and privilege APIs; even small signature or calling-convention mismatches would be severe. `clone` is especially sensitive due to its callback and variadic tail. The absence of visible project-local structs suggests the main ABI liability is correct libc compatibility.
- Study notes: line references show broad coverage across `ustfork.c`, with `daemon`/`fork` at the top and namespace/credential functions later, which suggests the source is organized as a family of wrappers rather than a single central entry point.
