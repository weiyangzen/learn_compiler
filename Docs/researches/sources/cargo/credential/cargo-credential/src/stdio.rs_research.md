# Research: sources/cargo/credential/cargo-credential/src/stdio.rs

## Purpose
Temporarily reattaches stdin and stdout to the user's console or tty while a credential provider runs, so interactive prompts do not interfere with the JSON protocol stream used between Cargo and the provider process.

## Important APIs/Data Structures
The main public API is `stdin_stdout_to_console<F, T>`. Internally it uses `ReplacementGuard` implementations under `imp` for Windows and Unix, plus platform constants such as `CONIN$`, `CONOUT$`, `/dev/tty`, and null-device fallbacks.

## Control Flow
`stdin_stdout_to_console` opens the console devices (or null devices if unavailable), installs replacement guards for stdin and stdout, executes the provided closure, and relies on guard `Drop` implementations to restore the original descriptors/handles afterward. The Windows implementation uses `GetStdHandle`/`SetStdHandle`, while the Unix one uses `dup`/`dup2`/`close`.

## Dependencies
Uses standard filesystem/I/O APIs, `libc` on Unix, and `windows-sys` on Windows.

## Integration Points
This helper is called from `cargo_credential::doit` immediately around `credential.perform`. It is what makes example providers free to prompt on stdin/stdout while Cargo still receives clean protocol JSON on the process pipes.

## Risks
Descriptor/handle replacement is inherently low-level and platform-sensitive. If restoration fails or provider code assumes different stdio semantics, the process can misroute user prompts or protocol output.

## Test/Build Signals
The in-file Unix/Windows-agnostic test validates that redirected stdin can be read through standard APIs after guard installation. The example integration test further proves the protocol stream remains clean.
