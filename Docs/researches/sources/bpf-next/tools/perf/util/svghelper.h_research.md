# Research: sources/bpf-next/tools/perf/util/svghelper.h

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/svghelper.h`
- Purpose: public interface for the SVG helper implementation.
- Important symbols/config: drawing entry points like `open_svg()`, `svg_process()`, `svg_pstate()`, wake/interrupt helpers, `svg_build_topology_map()`, and globals `svg_page_width`, `svg_highlight`, `svg_highlight_name`.
- Dependencies: only `u64` and forward declaration of `struct perf_env`.
- Integration role: lets other perf util code emit SVG timelines without exposing internal render state.
- Risks: API is stateful but the header exposes no lifecycle constraints beyond `open_svg()`/`svg_close()`; callers must know globals affect highlighting and page sizing.
- Study notes: the header matches the implementation closely and is the best index for available visual primitives.
