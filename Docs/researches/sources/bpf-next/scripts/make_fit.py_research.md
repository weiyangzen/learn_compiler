# Research: sources/bpf-next/scripts/make_fit.py

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/make_fit.py`
Builds a FIT image from a kernel, optional ramdisk, and a set of DTBs using `libfdt`; `parse_args()`, `build_fit()`, `_process_dtbs()`, and `run_make_fit()` are the main flow. It integrates external compressors via `COMP_TOOLS`, parallelizes DTB compression with `multiprocessing.Pool`, and optionally rewrites the FIT to external-data form with `mkimage -E -F`; key risks are dependence on host tools/`libfdt`, weak subprocess error checking in `compress_data()` (`subprocess.call()` result ignored), and `.cmd` file parsing assumptions when `--decompose-dtbs` is enabled.
