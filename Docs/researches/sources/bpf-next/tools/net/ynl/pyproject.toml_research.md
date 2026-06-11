# Research: sources/bpf-next/tools/net/ynl/pyproject.toml

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/pyproject.toml`
- Purpose: Python packaging/build metadata for the `pyynl` distribution.
- Important configuration:
  - Build backend: `setuptools.build_meta`, requiring `setuptools>=61.0`.
  - Project metadata: package name `pyynl`, version `0.0.1`, Python `>=3.9`.
  - Runtime deps: `pyyaml==6.*`, `jsonschema==4.*`.
  - Package discovery includes `pyynl` and `pyynl.lib`.
  - Console scripts: `ynl` -> `pyynl.cli:main`, `ynl-ethtool` -> `pyynl.ethtool:main`.
- Dependencies: ties the CLI and library modules into installable entry points.
- Integration role: this is the bridge from in-tree code to an installable Python toolchain.
- Risks: `ynl-ethtool` references `pyynl.ethtool`, which is not present in the provided subset, so its implementation cannot be verified from this prompt.
- Study notes: schema/doc/spec logic is meant to ship as a regular Python package, not only as kernel-tree scripts.
