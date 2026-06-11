# Research: sources/bpf-next/tools/net/ynl/pyynl/lib/__init__.py

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/pyynl/lib/__init__.py`
- Purpose: curated re-export layer for the Python library.
- Important symbols:
  - Spec/model exports from `nlspec.py`: `SpecAttr`, `SpecAttrSet`, `SpecEnumEntry`, `SpecEnumSet`, `SpecFamily`, `SpecOperation`, `SpecSubMessage`, `SpecSubMessageFormat`, `SpecException`.
  - Runtime exports from `ynl.py`: `YnlFamily`, `Netlink`, `NlError`, `NlPolicy`, `YnlException`.
  - Documentation export: `YnlDocGenerator`.
  - `__all__` defines the intended public API.
- Dependencies: directly ties together the spec parser, runtime protocol layer, and documentation generator.
- Integration role: this is the import surface the CLI uses and likely what external Python consumers should import from.
- Risks: public API stability is implied by re-export, so changes here can break both CLI and external callers.
- Study notes: this file is a good map of the subsystem’s conceptual layers: spec parsing, live protocol runtime, and doc generation.
