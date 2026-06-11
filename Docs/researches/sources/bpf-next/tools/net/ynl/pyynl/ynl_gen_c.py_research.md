# Research: sources/bpf-next/tools/net/ynl/pyynl/ynl_gen_c.py

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/pyynl/ynl_gen_c.py`
- Purpose: primary YNL code generator; reads a YAML netlink family spec and emits `user`, `kernel`, or `uapi` C headers/sources.
- Core model: `Family`, `Operation`, `AttrSet`, `EnumSet`, `Struct`, `Selector`, and a large `Type` hierarchy (`TypeScalar`, `TypeString`, `TypeNest`, `TypeSubMessage`, `TypeIndexedArray`, `TypeMultiAttr`, etc.) that map schema attribute kinds to generated C layout, parsing, put/free/setter helpers, and kernel `nla_policy` / user typol tables.
- Important flow: `Family.resolve()` builds root attribute sets, nested structs, selector passing, hooks, and kernel policy mode; `RenderInfo` captures per-op/per-mode emission context; `CodeWriter` handles indentation, wrapped prototypes, temp-file compare/write, and `#ifdef` blocks; `main()` parses CLI flags and dispatches to `render_uapi()` or user/kernel emission paths.
- Dependencies: local `lib` module types (`SpecFamily`, `SpecAttr`, etc.), `pyyaml`, filesystem tools (`tempfile`, `filecmp`, `shutil`), and kernel/YNL naming conventions. Generated code assumes `ynl.h`, netlink helpers, UAPI headers, and generated family headers exist.
- Integration role: this is the ABI-facing bridge from YAML specs to all generated C client/server stubs, policies, enum stringifiers, request/reply structs, nested free/parse/put routines, and family metadata.
- Risks/study notes: heavy state mutation during `resolve()`, many unsupported cases deliberately raise `Exception`; memory ownership is encoded by generation rules (`malloc/free`, `count/len/present` metadata), so schema mistakes can surface as generated leaks/double-frees or parse failures. Kernel policy generation changes behavior based on `kernel-policy` (`global`/`per-op`/`split`) and family type (`genetlink` vs classic raw netlink).
