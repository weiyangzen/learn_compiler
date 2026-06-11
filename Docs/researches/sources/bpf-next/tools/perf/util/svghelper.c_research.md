# Research: sources/bpf-next/tools/perf/util/svghelper.c

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/svghelper.c`
- Purpose: stateful SVG renderer for perf timeline views; converts timestamps/CPU topology into positioned `<rect>`, `<line>`, `<text>`, and wakeup markers.
- Important symbols/config: global render state `first_time`, `last_time`, `svg_page_width`, `svg_highlight`, `svg_highlight_name`, `topology_map`, `svgfile`; geometry constants `SLOT_MULT`, `SLOT_HEIGHT`, `MIN_TEXT_SIZE`.
- Dependencies: stdio/file I/O, Linux bitmap helpers, `perf_cpu_map` parsing, `perf_env` sibling topology strings, `/proc/cpuinfo`, and cpufreq sysfs.
- Integration role: used by higher-level perf visualization code to open/close an SVG, draw CPU/process/cstate/pstate regions, legends, and reorder CPU rows using `svg_build_topology_map()`.
- Risks: heavily global and non-reentrant; `time2pixels()` can divide by zero if `last_time == first_time`; `normalize_height()` returns `0.100` for `height >= 0.75`, which looks suspicious relative to the earlier thresholds; `topology_map` allocation has no visible free path; several helpers return pointers to static buffers.
- Study notes: topology remapping is built by parsing NUL-separated sibling strings from `perf_env`; rendering width scales with capture duration; many labels use rotated text and tiny point sizes, so output quality depends on timeline span.
