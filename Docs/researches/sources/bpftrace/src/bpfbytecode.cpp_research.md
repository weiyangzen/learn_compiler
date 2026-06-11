# Research: sources/bpftrace/src/bpfbytecode.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpfbytecode.cpp`
- Purpose: wraps libbpf `bpf_object`, discovers maps/programs from emitted ELF, loads programs, surfaces verifier failures, and wires global variables/map IDs.
- Important symbols:
  - Errors: `BpfLoadError`, `HelperVerifierError`.
  - Constructors from byte spans.
  - Discovery helpers: `get_global_var_section_name`.
  - Load path: `load_progs()`, `prepare_progs()`, `attach_external()`, `all_progs_loaded()`.
  - Map/program accessors: `getProgramForProbe`, `getMap`, `set_map_ids`, `update_global_vars`, `get_event_loss_counter`.
  - Verifier-log helpers: `check_helper_verifier_error`, `is_log_trimmed`, `is_stack_size_error`.
- Dependencies: libbpf object/program/map APIs, `RequiredResources`, `BTF`, `BPFfeature`, config, global vars subsystem, probe naming helpers.
- Integration role:
  - Primary userspace representation of compiled BPF ELF after LLVM/codegen.
  - Central place where attach metadata is pushed into programs before `bpf_object__load()`.
  - Converts verifier logs into friendlier, domain-specific errors.
- Risks:
  - Map and program discovery depend on naming conventions (`bpftrace_map_name`, generated function names, global-var section matching).
  - Verifier-log pattern matching is heuristic; better errors depend on kernel log wording remaining compatible.
  - `load_progs()` distinguishes program load failures from other object load failures imperfectly.
