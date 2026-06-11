# Research: sources/bpf-next/tools/perf/util/setup.py

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/setup.py`
- Purpose: setuptools build script for the `perf` Python extension module, with compiler/environment probing tailored to kernel-tool builds.
- Important symbols/config: required env vars `CC`, `srctree`, `PYTHON_EXTBUILD_LIB`, `PYTHON_EXTBUILD_TMP`; `clang_has_option()` probes compiler flag support; custom `build_ext`/`install_lib` redirect build directories; `Extension('perf', sources=[.../util/python.c])` defines the module.
- Dependencies: Python `setuptools`, `sysconfig`, `subprocess`, `shlex`, Linux source tree feature test file `tools/build/feature/test-hello.c`, and the external compiler specified by `CC`.
- Integration role: adapts Python extension compilation to perf’s nonstandard tree/build environment and strips GCC-centric sysconfig flags when building with clang.
- Risks: assumes env vars are present and valid; compiler detection is based on `cc -v` stderr text and may be brittle; `CC` tokenization only handles simple space-split command lines; mutating `sysconfig` globals can have surprising side effects in reused build environments.
- Study notes: the key design is “probe then subtract” for unsupported clang flags, rather than maintaining a static allowlist; the extension itself is built from `tools/perf/util/python.c`, not from the scripting-engine file above.
