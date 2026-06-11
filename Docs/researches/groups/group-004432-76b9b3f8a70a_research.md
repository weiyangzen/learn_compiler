## `sources/bpf-next/tools/net/ynl/lib/ynl.c`
- Purpose: C runtime for YNL sockets and message exchange. It builds/sends netlink/genetlink requests, parses replies/ACKs/dumps/notifications, validates response attributes against generated policy tables, and turns kernel extack metadata into readable errors.
- Important symbols:
  - Error helpers/macros: `__yerr_*`, `yerr()`, `perr()`, `ynl_err_reset()`.
  - Extack path reporting: `ynl_err_walk*()`, `ynl_ext_ack_check()`.
  - Message lifecycle: `ynl_msg_start()`, `ynl_msg_end()`, `ynl_gemsg_start*()`.
  - Reply parsing: `__ynl_sock_read_msgs()`, `ynl_cb_error()`, `ynl_cb_done()`, `ynl_check_alien()`.
  - Request execution: `ynl_exec()`, `ynl_exec_dump()`.
  - Socket/family setup: `ynl_sock_create()`, `ynl_sock_read_family()`, `ynl_get_family_info_*()`.
  - Notification queueing: `ynl_ntf_parse()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`.
- Dependencies: relies on Linux netlink/genetlink headers and many helpers/types from `ynl.h` / `ynl-priv.h` such as attribute iterators, policy structs, parse callback codes, generated notification tables, and buffer constants.
- Integration role: this is the shared low-level engine that generated family-specific C bindings plug into via `struct ynl_family`, parse callbacks, policy tables, notification alloc/free hooks, and request state structs.
- Risks:
  - `ynl_get_family_info_cb()` initializes `found_id` to `true`, so the “Family ID missing” branch is effectively unreachable; that looks like a logic bug.
  - `#define NLMSGERR_ATTR_MAX (NLMSGERR_ATTR_MAX + 2)` depends on macro replacement order to extend older kernel extack enums; it is clever but brittle to read/maintain.
  - `ynl_exec_dump()` returns `-1` on parse failure after partially building a list and still terminates it with `YNL_LIST_END`; callers need to treat nonzero return as authoritative.
- Study notes: the key design pattern is “generated metadata drives generic runtime.” Request-side `ys->req_policy` and response-side `rsp_policy` let one generic implementation validate, decode extack offsets, and parse async notifications without hardcoding per-family logic.

## `sources/bpf-next/tools/net/ynl/lib/ynl.h`
- Purpose: public C API surface for the YNL runtime.
- Important symbols:
  - `enum ynl_error_code` defines library-specific failures beyond plain `errno`.
  - `struct ynl_error` is the main error-reporting object exposed through `struct ynl_sock.err`.
  - `struct ynl_family` is generated metadata used to instantiate a socket.
  - `struct ynl_sock` is the opaque-ish runtime state container; only `err` is meant for normal consumers.
  - Convenience APIs: `ynl_sock_create()`, `ynl_sock_destroy()`, `ynl_subscribe()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, `ynl_ntf_free()`, `ynl_socket_get_fd()`.
  - Dump helpers: `ynl_dump_foreach`, `ynl_dump_empty()`, `ynl_has_ntf()`.
- Dependencies: includes kernel genetlink/types headers and private runtime definitions from `ynl-priv.h`.
- Integration role: generated family headers/code will expose typed request/reply wrappers on top of these generic structs and functions.
- Risks:
  - `struct ynl_sock` exposes many internals in the header; callers can technically depend on non-public fields despite comments warning otherwise.
  - `ynl_dump_empty()` depends on the sentinel `YNL_LIST_END`, which is defined elsewhere; misuse of raw dump pointers would be easy.
- Study notes: the API intentionally keeps notification and dump traversal minimal and C-friendly rather than object-oriented; most type richness is expected to come from codegen.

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

## `sources/bpf-next/tools/net/ynl/pyynl/__init__.py`
- Purpose: package marker for `pyynl`.
- Important symbols/configuration: none; file is empty.
- Dependencies: none directly.
- Integration role: enables `pyynl` as an importable package namespace.
- Risks: no re-exports here, so consumers must import submodules explicitly or go through `pyynl.lib`.
- Study notes: the real public Python surface is consolidated under `pyynl.lib`, not the top-level package.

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

## `sources/bpf-next/tools/net/ynl/pyynl/lib/doc_generator.py`
- Purpose: converts YAML netlink specs into RST documentation, adding source line annotations to make generated docs traceable back to YAML.
- Important symbols:
  - `NumberedSafeLoader` injects `__lineno__` into parsed mappings.
  - `RstFormatters` centralizes formatting primitives for sections, labels, fields, bullets, refs, and titles.
  - `YnlDocGenerator` provides structured parsers: `parse_operations()`, `parse_definitions()`, `parse_attr_sets()`, `parse_sub_messages()`, `parse_yaml()`, `parse_yaml_file()`.
- Dependencies: uses `yaml.SafeLoader`; references schema concepts by convention only, not by `SpecFamily`.
- Integration role: standalone documentation pipeline for YAML specs, parallel to but separate from the live spec/runtime parser.
- Risks:
  - Assumes many fields exist in expected shapes (`operation["doc"]`, `entry["attributes"]`, etc.); malformed but loadable YAML will fail with raw `KeyError`.
  - `parse_do()` iterates dict keys in source order and emits most values as plain strings, so richer nested structures outside known keys are only lightly handled.
- Study notes: unlike `nlspec.py`, this module works directly on raw YAML dict/list structures. The added `.. LINENO` comments are the main implementation-specific feature worth remembering.

## `sources/bpf-next/tools/net/ynl/pyynl/lib/nlspec.py`
- Purpose: object model and resolver for YAML netlink specifications. It loads YAML, validates against schema, constructs enums/attrs/structs/sub-messages/operations/mcast groups, and resolves cross-references iteratively.
- Important symbols:
  - Base machinery: `SpecException`, `SpecElement`, `resolve()`, `add_unresolved()`.
  - Definitions: `SpecEnumSet` / `SpecEnumEntry`, `SpecStruct` / `SpecStructMember`.
  - Attribute modeling: `SpecAttr`, `SpecAttrSet`.
  - Polymorphism: `SpecSubMessage`, `SpecSubMessageFormat`.
  - Operations/family: `SpecOperation`, `SpecMcastGroup`, `SpecFamily`.
  - Operation ID assignment logic: `_dictify_ops_unified()` and `_dictify_ops_directional()`.
- Dependencies: `pyyaml` for loading, optional `jsonschema` imported lazily, standard `collections` and `importlib`.
- Integration role: foundational metadata layer consumed by the Python runtime (`YnlFamily`) and by spec-oriented tooling. It translates human YAML into ordered, code-friendly objects plus request/reply lookup tables.
- Risks:
  - Resolution uses repeated retries catching `KeyError`/`AttributeError`; cyclic or malformed references eventually raise the last exception, which may be accurate but not very user-friendly.
  - `SpecAttrSet` subset handling depends on the referenced parent set already existing in `family.attr_sets`; ordering works because of iterative resolution, but debugging failures could be subtle.
  - Directional op ID computation is dense and stateful; changes to spec semantics here would affect request/reply matching broadly.
- Study notes: `SpecFamily.resolve()` is the central pass. It first instantiates definitions and attr sets, then sub-messages, then operations, then derives lookup maps like `req_by_value`, `rsp_by_value`, `ops`, and `ntfs`. Understanding those maps is key to understanding `ynl.py`.

## `sources/bpf-next/tools/net/ynl/pyynl/lib/ynl.py`
- Purpose: Python implementation of YNL protocol execution and decoding. It combines live kernel family discovery, netlink/genetlink framing, spec-driven encode/decode, extack interpretation, notification polling, and policy introspection.
- Important symbols:
  - Protocol constants/errors: `Netlink`, `YnlException`, `NlError`, `ConfigError`.
  - Policy and message parsing: `NlPolicy`, `NlAttr`, `NlAttrs`, `NlMsg`, `NlMsgs`, `GenlMsg`.
  - Generic netlink helpers: `_genl_msg*()`, `_genl_load_families()`, `_genl_policy_dump()`, `_genl_decode_policy()`.
  - Protocol abstraction: `NetlinkProtocol`, `GenlProtocol`.
  - Scope-aware attribute lookup: `SpaceAttrs`.
  - Main runtime class: `YnlFamily`, especially `_add_attr()`, `_decode()`, `_encode_struct()`, `_decode_struct()`, `_ops()`, `do()`, `dump()`, `do_multi()`, `get_policy()`, `poll_ntf()`.
- Dependencies: standard `socket`, `struct`, `selectors`, `queue`, `time`, `ipaddress`, `uuid`; spec metadata from `SpecFamily`.
- Integration role: this is the live Python analogue of the C runtime. It subclasses `SpecFamily`, binds each operation as a callable method, and uses spec metadata to encode requests and decode replies/notifications.
- Risks:
  - `_encode_struct()` mutates the caller-provided `vals` dict via `pop()`. When the same dict is reused later or expected intact, this can cause surprising side effects.
  - Several paths print diagnostics directly to stdout/stderr (`check_ntf()`, `_recv_dbg_print()`, unexpected-message handling) instead of routing through structured logging/exceptions.
  - `_decode()` catches all exceptions only to print context and re-raise; useful for debugging, but noisy for library consumers.
  - `_decode_extack_path()` only handles certain nested forms (`nest`, `sub-message`) and can fail on more exotic layouts.
- Study notes:
  - Runtime flow is: load spec via `SpecFamily`, resolve live kernel family IDs via `GenlProtocol`, encode request from spec with `_encode_message()`, send batched payload in `_ops()`, decode reply messages with protocol-specific wrappers plus attr-set-driven `_decode()`.
  - `process_unknown` is an important mode switch: with it enabled, unknown enum values/attributes are preserved as `Unknown(...)` / `UnknownAttr(...)` instead of hard-failing.
  - Policy querying (`get_policy()`) is kernel-state introspection, not spec validation; it complements but does not replace YAML schema/spec checks.
