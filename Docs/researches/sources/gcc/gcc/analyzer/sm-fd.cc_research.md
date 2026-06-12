# Research: sources/gcc/gcc/analyzer/sm-fd.cc

## Purpose
`sm-fd.cc` implements the analyzer state machine for POSIX file descriptors and several socket APIs. It tracks open/closed/unchecked descriptors, access modes, socket lifecycle phases, and API misuse, and it also registers known-function handlers that bifurcate success and failure outcomes for calls such as `socket`, `bind`, `listen`, `accept`, `connect`, and `pipe`.

## Important APIs and data structures
- Enums `access_mode`, `access_directions`, `dup`, and `expected_phase` encode access semantics, duplication forms, and socket protocol phases.
- `fd_state_machine` derives from `state_machine` and declares the tracked states: unchecked and validated regular FDs, invalid/closed constants, several socket states (`new`, `bound`, `listening`, `connected`), and a terminal `m_stop`.
- Helper predicates such as `is_unchecked_fd_p`, `is_valid_fd_p`, `is_socket_fd_p`, `is_readonly_fd_p`, and `valid_to_unchecked_state` centralize state classification.
- Diagnostic classes (`fd_leak`, `fd_access_mode_mismatch`, `fd_double_close`, `fd_use_after_close`, `fd_use_without_check`, `fd_phase_mismatch`, `fd_type_mismatch`) provide the warning layer.
- `on_stmt`, `on_open`, `on_creat`, `on_close`, `on_read`, `on_write`, `check_for_dup`, and `check_for_fd_attrs` handle direct statement-level updates and attribute-based API checking.
- Socket-specific paths are modeled by `on_socket`, `on_bind`, `on_listen`, `on_accept`, and `on_connect`.
- `get_fd_state` and `region_model::mark_as_valid_fd` are the bridge from generic region-model code back into this state machine.
- Known-function classes `kf_socket`, `kf_bind`, `kf_listen`, `kf_accept`, `kf_connect`, `kf_isatty`, `kf_pipe`, and `kf_read` plug this logic into the analyzer's call-modeling framework.

## Control flow
There are two main flows. First, statement-level handling in `on_stmt` recognizes common libc calls like `open`, `creat`, `close`, `read`, `write`, and `dup*`, then updates or checks the descriptor state directly. Newly opened descriptors begin in an unchecked state whose access mode is derived from `O_ACCMODE` flags. Conditions like `fd != -1` or `fd >= 0` drive transitions from unchecked to valid, while equality with failure values moves descriptors to `m_invalid`.

The second flow is known-function bifurcation for path-sensitive APIs. Each `kf_*` class splits the path into success and failure outcomes. On success, the handler often creates a fresh conjured `svalue` for a new descriptor, constrains it to be nonnegative, and updates both the region model and the FD state map. On failure, handlers generally force the return value to `-1` or `0` and set `errno`. Socket APIs additionally check descriptor kind and lifecycle phase, validate or materialize pointed-to address buffers, and reject infeasible success branches when the current state proves the call impossible.

## Dependencies
- Analyzer state-machine infrastructure: `sm.h`, `sm_context`, `sm_state_map`, `pending-diagnostic`, `call_details`, `call-info`, and `known_function`.
- `region_model` for constraint addition, pointer dereference, region writes, `errno` updates, and conjured symbolic values.
- GCC frontend metadata such as stashed constants (`O_RDONLY`, `SOCK_STREAM`) and function attributes (`fd_arg`, `fd_arg_read`, `fd_arg_write`).

## Integration points
- `make_fd_state_machine` exposes the machine to the analyzer engine.
- `register_known_fd_functions` installs call handlers into `known_function_manager`.
- `region_model::mark_as_valid_fd` is implemented here so other models, notably `pipe`, can stamp freshly created descriptors as valid.
- Path-sensitive diagnostics depend on `region_model_context` for warnings and bifurcation.
- `kf_read::impl_call_pre` interacts with the memory model by clobbering the target buffer with a conjured value to avoid stale uninitialized-read reports.

## Risks
- The model intentionally approximates real POSIX behavior. For example, `read` is modeled as fully clobbering the buffer, and some socket states collapse to `m_stop` when precision would otherwise get expensive.
- Correctness depends on frontend constants and attributes being available; missing stashed constants degrade access-mode or socket-type precision.
- The same descriptor can be checked both through direct statement hooks and through known-function modeling, so maintaining consistent semantics across both paths is important.
- Path feasibility is partly enforced through added constraints; if those constraints are too weak or too strong, the analyzer may miss warnings or prune valid paths.

## Test/build signals
- The file is compiled only under `ENABLE_ANALYZER`.
- It wires many warnings to explicit analyzer options, making it a likely focus of regression tests for misuse patterns.
- `register_known_fd_functions` and `make_fd_state_machine` are hard integration signals: build success requires this file to link cleanly into both the state-machine registry and the known-function registry.
- There is no dedicated local selftest block, so expected coverage is through analyzer end-to-end tests for descriptor, socket, and attribute misuse.
