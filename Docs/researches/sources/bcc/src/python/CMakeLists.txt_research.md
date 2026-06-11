# Research: sources/bcc/src/python/CMakeLists.txt

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/python/CMakeLists.txt`
Purpose: CMake logic for staging Python sources, generating templated `.py` files, building source distributions, and installing Python bindings for one or more Python commands.

Important symbols/configuration: defaults `PYTHON_CMD` to `python3`; appends Debian `--install-layout deb` unless disabled; copies `.py` files and configures `.py.in` templates into per-interpreter build dirs. For each interpreter, it creates an `sdist` target `bcc_py_<escaped-cmd>` and installs via `setup.py install ... --record`.

Dependencies/integration: depends on `setup.py`, `REVISION`, `CMAKE_INSTALL_PREFIX`, and optionally `PYTHON_PREFIX`/`PY_SKIP_DEB_LAYOUT`. It is the Python packaging/build bridge for the repo.

Risks: relies on legacy `setup.py sdist/install` flows rather than modern PEP 517 tooling. `foreach(PY_CMD ${PYTHON_CMD})` means multi-interpreter handling depends on how `PYTHON_CMD` is passed and tokenized by CMake.

Study notes: the build process is staging-based: source files are first mirrored into `${CMAKE_CURRENT_BINARY_DIR}/bcc-<python>`, then packaging/installation runs from that generated tree.
