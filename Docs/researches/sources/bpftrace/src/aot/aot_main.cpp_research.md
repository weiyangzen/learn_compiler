# Research: sources/bpftrace/src/aot/aot_main.cpp

Source group: `group-004687-8d07c87bf02f`
Grouped report: `Docs/researches/groups/group-004687-8d07c87bf02f_research.md`

## `sources/bpftrace/src/aot/aot_main.cpp`
Purpose: runtime entrypoint for generated AOT binaries; it loads embedded bytecode/resources from `argv[0]` and runs them. Important behavior: supports limited CLI (`-f`, `-o`, `-q`, `-v`, `-d`, `-h`, `-V`), forbids direct execution of the shim itself, rejects positional parameters, passes `--named` args through as `named_params`, and calls `run_bpftrace()`. Dependencies/integration: couples AOT loader with normal runtime execution/logging/privilege checks/libbpf print hook. Risks/study notes: CLI is intentionally narrower than regular `bpftrace`; comment notes missing serialization of C enum definitions, so some runtime printing remains incomplete.
