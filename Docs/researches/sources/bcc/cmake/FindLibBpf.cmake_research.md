# Research: sources/bcc/cmake/FindLibBpf.cmake

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/cmake/FindLibBpf.cmake`
- Purpose: locate system `libbpf` headers and shared/static libraries when using packaged libbpf instead of the submodule.
- Important symbols/deps: populates `LIBBPF_INCLUDE_DIR`, `LIBBPF_LIBRARIES`, `LIBBPF_STATIC_LIBRARIES`, and `LIBBPF_FOUND`; searches standard include/lib paths and environment overrides.
- Integration/risk/study: build choice between submodule and system package flows through this file; the temporary `PATHS` list is overloaded with library results, which is slightly awkward but sufficient for `FIND_PACKAGE_HANDLE_STANDARD_ARGS`.
