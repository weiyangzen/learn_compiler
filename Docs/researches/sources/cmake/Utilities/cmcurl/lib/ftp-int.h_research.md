# Research: sources/cmake/Utilities/cmcurl/lib/ftp-int.h

## Purpose
Defines the internal state machine values and per-easy/per-connection data structures that back curl’s FTP protocol implementation, including wildcard-download support.

## Important APIs/Data Structures
- FTP state enum values from `FTP_STOP` through `FTP_QUIT` and `FTP_LAST`.
- `typedef unsigned char ftpstate`: compact storage for the state machine.
- `struct ftp_wc`
  - parser pointer
  - backup of original write callback and output stream while LIST parsing is temporarily installed
- `struct FTP`
  - `path` and optional owned `pathalloc`
  - `transfer` of type `curl_pp_transfer`
  - `downloadsize`
- `struct pathcomp`: start/length slices into decoded FTP paths.
- `struct ftp_conn`
  - `pingpong pp` control-channel engine
  - authentication-related strings
  - parsed path state (`file`, `rawpath`, `dirs`, `prevpath`)
  - transfer mode and server OS data
  - counters and booleans used by the FTP FSM
  - wildcard-derived known file size
- metadata keys:
  - `CURL_META_FTP_EASY`
  - `CURL_META_FTP_CONN`

## Control Flow
- This header defines the state vocabulary used by `ftp.c`:
  - connect/login/auth/PWD setup states
  - quote and prequote states
  - path navigation, type/size/rest negotiation
  - active/passive data-connection setup
  - RETR/STOR/LIST transfer states
  - shutdown state
- `struct ftp_conn` is explicitly connection-oriented, while `struct FTP` is easy-handle oriented; `ftp.c` uses metadata attachment to keep those lifetimes separate for connection reuse.

## Dependencies
- `pingpong.h` for the shared line-oriented protocol engine.
- Forward declarations for `ftp_parselist_data` and wildcard parser support.
- Curl bitfield macros and common core types from `curl_setup.h`.

## Integration Points
- `ftp.c` is the direct consumer of every type here.
- `ftplistparser.c` interacts with `struct ftp_wc` and the wildcard state carried through `struct WildcardData`.
- `getinfo.c` indirectly exposes some FTP-derived fields such as entry path gathered through this machinery.

## Risks
- The state enum is dense and manually coordinated with debug name tables in `ftp.c`; adding or reordering states requires keeping those parallel structures synchronized.
- Because connection reuse depends on `prevpath`, `entrypath`, SSL mode, and auth settings stored here, stale or partially cleaned fields can corrupt later transfers.
- Compact `unsigned char` state storage assumes the enum remains within range.

## Test/Build Signals
- Structural build signal: FTP-enabled builds need these declarations to remain aligned with `ftp.c`.
- Runtime coverage should include connection reuse, wildcard mode, active/passive data paths, and SSL control/data channel combinations.
