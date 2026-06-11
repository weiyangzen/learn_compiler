# Research: sources/bpf-next/tools/testing/selftests/drivers/net/psp_responder.c

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/psp_responder.c`
Purpose: remote control/data-plane helper for `psp.py`, accepting a control connection plus one data connection at a time and optionally configuring PSP associations through YNL-generated APIs. Important symbols: `conn_setup_psp()` allocates RX assoc, exchanges SPI/key over the TCP stream, then programs TX assoc; `run_session()` multiplexes server/control/data sockets with `poll()` and parses simple NUL-terminated commands; `psp_dev_set_ena()` temporarily enables all supported PSP versions on the chosen device. Dependencies: `ynl.h`, generated `psp-user.h`, kernel PSP family support, and a reachable PSP-capable interface. Integration role: acts as the remote peer whose behavior the Python suite probes. Risks/study notes: command parsing is ad hoc and relies on short fixed messages plus manual buffer compaction; `send(..., MSG_WAITALL)` is unusual on stream sockets and worth checking against platform behavior.
