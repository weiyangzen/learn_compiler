# Research: sources/bpf-next/tools/net/ynl/pyynl/lib/ynl.py

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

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
