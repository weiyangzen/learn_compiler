# Research: sources/bpf-next/net/mptcp/protocol.h

Source group: `group-004101-358f2e1cff00`
Grouped report: `Docs/researches/groups/group-004101-358f2e1cff00_research.md`

## `sources/bpf-next/net/mptcp/protocol.h`

- Purpose: shared internal contract for the MPTCP implementation. It defines protocol constants, main state structures, inline helpers, lock/context expectations, and cross-file function prototypes.
- Important symbols/configuration: option/subtype/length macros, DSS/PRIO/RST flags, work/callback flag enums, `struct mptcp_sock`, `struct mptcp_subflow_context`, `struct mptcp_pm_data`, `struct mptcp_data_frag`, `struct mptcp_options_received`, and helper macros like `mptcp_for_each_subflow`.
- Dependencies: Linux TCP/inet/genetlink headers plus UAPI `linux/mptcp.h` and reset-reason definitions. Many exported prototypes bind together protocol, scheduler, token, PM, sockopt, subflow, and diag code.
- Integration role: almost every other file in this subset depends on these layouts and inlines. Helpers here encode core invariants: sequence comparison, queue access, fallback checks, receive-window math, delegated-action scheduling, timeout helpers, sndbuf propagation, and PM mode tests.
- Risks: several struct members are grouped into `reset` regions and zeroed wholesale, so extending them requires preserving reset semantics; many helpers assume specific caller context and lock ownership only documented in comments; debug builds redefine `tcp_sk()`/`mptcp_sk()` to catch wrong-socket misuse.
- Study notes: this file is the map for the subsystem. Read the comments around `mptcp_sock`, `mptcp_subflow_context`, `mptcp_try_fallback()`, delegated actions, and PM helpers before diving deeper into implementation files.
