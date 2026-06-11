# Research: sources/binutils-gdb/readline/readline/input.c

Source group: `group-000590-9129f75dda70`
Grouped report: `Docs/researches/groups/group-000590-9129f75dda70_research.md`

## `sources/binutils-gdb/readline/readline/input.c`
Purpose: low-level input buffering, polling, timeout handling, and key acquisition for readline, including select/pselect/SIGALRM and Windows console branches. Important symbols/configuration: hook pointers `rl_event_hook`, `rl_signal_event_hook`, `rl_timeout_event_hook`, `rl_input_available_hook`, `rl_getc_function`; the ring buffer `ibuffer` with `push_index/pop_index`; timeout APIs `rl_set_keyboard_input_timeout`, `rl_set_timeout`, `rl_timeout_remaining`, and key readers `rl_read_key`, `rl_getc`.

Dependencies/integration: central to the entire editor loop, feeding keymaps, isearch, macros, and bracketed paste; uses RL state macros from internal headers, multibyte helpers from `mbutil.c`, and system `select/pselect/ioctl/read/fcntl/signal` APIs. Risks/study notes: behavior is highly platform-conditional and signal-sensitive, with subtle EOF/EINTR/EAGAIN paths; the buffer code intentionally uses a sentinel slot and wrap rules that are easy to misread, and timeout behavior differs materially depending on whether select-like APIs are available.
