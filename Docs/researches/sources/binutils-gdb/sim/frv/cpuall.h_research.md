# Research: sources/binutils-gdb/sim/frv/cpuall.h

Source group: `group-000611-c53eac639c8a`
Grouped report: `Docs/researches/groups/group-000611-c53eac639c8a_research.md`

## `sources/binutils-gdb/sim/frv/cpuall.h`
- **Purpose:** umbrella generated header for FR-V simulator CPU-family selection. It conditionally pulls in the concrete CPU-family headers and exposes machine descriptors for each supported FR-V model.
- **Important symbols/configuration:**
  - `#ifdef WANT_CPU_FRVBF` includes `eng.h`, `cpu.h`, and `decode.h`; this is the compile-time gate for the concrete FRVBF implementation.
  - `extern const SIM_MACH frv_mach, fr550_mach, fr500_mach, tomcat_mach, fr400_mach, fr450_mach, simple_mach;` declares machine descriptors used to select architectural variants.
  - When `WANT_CPU` is not defined, fallback minimal definitions of `struct argbuf` and `struct scache` are provided so common code can compile without pulling full CPU-specific payloads.
- **Dependencies:** depends on the simulator framework types `SIM_MACH`, `IADDR`, and `IDESC`; on FR-V generated headers `eng.h`, `cpu.h`, and `decode.h`; and on preprocessor configuration macros `WANT_CPU_FRVBF` and `WANT_CPU`.
- **Integration role:** this header is the front door for code that needs FR-V machine selection without necessarily binding to one concrete CPU layout. It lets build-time configuration choose whether to expose the full FRVBF decode/CPU interface or only generic cached-instruction shells.
- **Risks:**
  - The layout of `argbuf`/`scache` differs depending on `WANT_CPU`; inconsistent macro settings across translation units would create type/layout mismatches.
  - Only `WANT_CPU_FRVBF` is handled here, so support for other FR-V families appears to flow through shared machine descriptors rather than separate per-family headers in this file.
  - As a generated aggregator, edits should be treated as disposable.
- **Study notes:** read this after `cpu.h`. Its main value is understanding compile-time assembly of the simulator: which concrete headers get exposed, and how generic code can avoid depending on the full CPU-specific `argbuf` definition.
