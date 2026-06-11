# Research: sources/binutils-gdb/sim/cris/rvdummy.c

Source group: `group-000608-ee0c5cec72d3`
Grouped report: `Docs/researches/groups/group-000608-ee0c5cec72d3_research.md`

## `sources/binutils-gdb/sim/cris/rvdummy.c`

- Purpose: standalone test driver for the CRIS remote-virtual-component simulator framework. It opens a TCP connection, reads script files, and exchanges binary command packets with the simulator.
- Important symbols/configuration:
  - `#if !WITH_HW` provides a trivial `main` returning `2`, avoiding build-time dependency on hardware support.
  - `enum rv_command` defines protocol command IDs: register read/write, IRQ, memory read/write, mailbox operations, and watchdog.
  - CLI options come from `longopts[]`: `--port`, `--timeout`, `--verbose`. Globals: `port = 10000`, `timeout = 30000`, `verbose`.
  - `setupsocket()` creates a single-client TCP listener and returns the accepted connection fd.
  - `h2le32()` serializes 32-bit values in little-endian without BFD.
  - `send_output()` and `expect_input()` implement blocking byte-stream protocol I/O with strict validation.
  - `handle_input()` is the core script interpreter. Supported line prefixes:
    - `@` include another file
    - `i` expect raw input bytes
    - `o` send raw output bytes
    - `r` / `w` register read/write transactions
    - `t` sleep in milliseconds via `select`
    - `W` expect watchdog packet
    - `I` send IRQ packet
    - `s` DMA store to CPU memory
    - `l` DMA load from CPU memory and verify returned payload
  - `handle_input_file()` iterates line-by-line and delegates to `handle_input()`.
- Dependencies:
  - Uses GDB/binutils support headers (`defs.h`, `getopt.h`, `libiberty.h`) plus POSIX sockets, `select`, file I/O, and libc parsing.
  - Protocol framing is hardcoded in this file; there is no shared schema layer visible here.
- Integration role: this is an external harness for scripted protocol testing of the simulator’s remote virtual component interface. It validates low-level packet format and command sequencing rather than CPU execution semantics.
- Risks:
  - `timeout` is parsed but never applied to socket operations; the option currently has no visible effect.
  - `send_output()` advances `nbytes` but not `buf`; partial writes would resend the same prefix forever or corrupt framing.
  - `handle_input_file()` unconditionally does `buf[strlen(buf) - 1] = 0`; an empty string or line without newline would be mishandled.
  - Syntax-error reporting prints `strerror(errno)` instead of the offending line contents, which can obscure parser failures.
  - Fixed-size buffers (`bytes[1024]`, `buf[2048]`) have no visible overflow checks while parsing long hex payloads.
- Study notes:
  - Packet format is length-prefixed, little-endian, with command byte at `bytes[2]`; register/memory commands then pack address and payload size/value.
  - This is best read as a tiny DSL interpreter for protocol traces; understanding the line prefixes gives most of the file quickly.
  - The mailbox command IDs exist in `enum rv_command`, but no visible script commands exercise them here.
