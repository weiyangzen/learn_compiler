# Research: sources/bpf-next/tools/net/ynl/pyynl/cli.py

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/pyynl/cli.py`
- Purpose: end-user CLI for listing specs, validating them, executing do/dump/multi operations, querying kernel policy, and subscribing to notifications.
- Important symbols/configuration:
  - Schema/spec discovery: `SYS_SCHEMA_DIR`, `RELATIVE_SCHEMA_DIR`, `schema_dir()`, `spec_dir()`.
  - Output helpers: `Colors`, `color()`, `term_width()`, `YnlEncoder`.
  - Documentation rendering helpers: `print_attr_list()`, `print_mode_attrs()`, `do_doc()`.
  - Main flow: `main()` builds `argparse` groups for family/spec selection, ops, JSON I/O, notification watching, raw netlink flags, schema control, and debug knobs.
- Dependencies: imports `YnlFamily`, `Netlink`, `NlError`, `SpecFamily`, `SpecException`, `YnlException` from `pyynl.lib`; also depends on the filesystem layout of installed or in-tree netlink schema/spec directories.
- Integration role: thin orchestration layer over the Python YNL library and spec parser. It exposes spec introspection and protocol execution without embedding netlink encoding logic itself.
- Risks:
  - `sys.path.append()` mutates import resolution based on script location; workable for in-tree use, but not ideal packaging hygiene.
  - `json.loads(args.json_text)` and multi-op JSON parsing are unguarded until the main try/except block; malformed JSON raises standard exceptions rather than YNL-specific errors.
  - `--policy` mutates `args.do` / `args.dump` to suppress execution after printing policy, which is simple but slightly non-obvious.
- Study notes: useful entry points for understanding behavior are `args.family/spec` resolution, `YnlFamily(...)` construction, and the split between spec-only modes (`--validate`, listing/doc output) and live-kernel modes (`--do`, `--dump`, `--subscribe`, `--policy`).
