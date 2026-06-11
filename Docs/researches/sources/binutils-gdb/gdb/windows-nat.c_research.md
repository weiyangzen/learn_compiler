# Research: sources/binutils-gdb/gdb/windows-nat.c

Source group: `group-000402-ecbd967ea8dc`
Grouped report: `Docs/researches/groups/group-000402-ecbd967ea8dc_research.md`

## `sources/binutils-gdb/gdb/windows-nat.c`
- Purpose: full native Windows process-debugging backend for GDB, including attach/create, wait/resume, non-stop/all-stop event handling, thread lifecycle, DLL tracking, memory/register access, detach/kill, Cygwin-specific signal interception, and command/runtime configuration.
- Core architecture: `windows_nat_target` runs a dedicated `process_thread` because some Win32 debug APIs must be called from the attaching/creating thread; the main thread communicates through `m_queue`, `m_pushed_event`, `m_response_event`, and `m_wait_event`. `m_last_debug_event`, `m_debug_event_pending`, and `m_continued` coordinate event ownership between the worker and the GDB core.
- Key flows: `attach`/`create_inferior` initialize process state, then `do_initial_windows_stuff` consumes startup events up to the initial breakpoint; `wait` loops over `get_windows_debug_event`, handling pending synthetic stops and translating Win32 debug events to `target_waitstatus`; `resume` uses `prepare_resume` plus `windows_continue`; `detach` flushes `DBG_REPLY_LATER` events before `DebugActiveProcessStop`.
- Important configuration and commands: booleans `debug_exec`, `debug_events`, `debug_memory`, `debug_exceptions`, `new_console`, `new_group`, `useshell`, and `cygwin_exceptions`; `signal-event` CLI command supports Windows JIT-debugger handoff.
- Dependencies/integration: deep coupling with Win32 debug APIs (`WaitForDebugEvent`, `ContinueDebugEvent`, `DebugActiveProcess`, `CreateProcess`, `SuspendThread`, `Read/WriteProcessMemory`, etc.), GDB inferior/thread/target layers, nat/windows shared code, DLL/xml machinery, and Cygwin conversion/runtime APIs under `__CYGWIN__`.
- Risks: this file is concurrency- and state-machine-heavy. The most fragile areas are `DBG_REPLY_LATER` bookkeeping, detach while events are in flight, suspended-thread pending events, and Cygwin signal-thread coordination. There are also platform splits for WOW64, shell launching, and manual command-line redirection emulation on non-Cygwin Windows.
- Study notes: the large file header comment is essential design documentation. Read in this order: intro comment, `process_thread`/`do_synchronously`, `get_windows_debug_event`, `wait`, `windows_continue`/`prepare_resume`, then `detach`. For startup and process creation, compare Cygwin and non-Cygwin branches in `create_inferior`.
