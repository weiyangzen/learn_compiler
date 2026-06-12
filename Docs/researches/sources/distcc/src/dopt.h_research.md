# Research: sources/distcc/src/dopt.h

## Purpose
`dopt.h` exposes the global configuration variables populated by `dopt.c` and the `distccd_parse_options()` entry point.

## Important APIs/Data Structures
- `distccd_parse_options(int argc, const char *argv[])`.
- Global daemon configuration exports such as `opt_allowed`, `arg_port`, `arg_max_jobs`, `arg_pid_file`, `opt_no_fork`, `opt_no_detach`, `opt_enable_tcp_insecure`, `arg_log_file`, `opt_listen_addr`, `opt_niceness`, `arg_sysroot`, and optional Linux/Avahi/GSS fields.

## Control Flow
The header has no executable control flow; it exists so daemon startup, signal handling, authentication, and accept-loop code can read the parsed configuration.

## Dependencies
It depends on `struct dcc_allow_list` being visible from prior includes. Several conditional declarations depend on `HAVE_LINUX`, `HAVE_AVAHI`, and `HAVE_GSSAPI`.

## Integration Points
`daemon.c`, `dparent.c`, `dsignal.c`, and auth modules use these globals to decide runtime behavior after `distccd_parse_options()` completes.

## Risks
This interface is entirely global-state based. That simplifies old-style C integration but makes it easy for distant modules to depend on parser side effects or mutate configuration unexpectedly.

## Test/Build Signals
Build-time signal is successful compilation of all daemon consumers. Functional confidence comes from end-to-end option parsing and subsequent daemon behavior, not from the header alone.
