## `sources/bpf-next/drivers/accessibility/speakup/kobjects.c`
- Purpose: implements Speakup’s sysfs surface under `/sys/accessibility/speakup`, including core settings, punctuation classes, i18n message groups, keymap import/export, character descriptions, and current synth/version reporting.
- Important symbols: `chars_chartab_show/store`, `keymap_show/store`, `punc_show/store`, `spk_var_show/store` (exported for synth drivers), `message_show/store`, `speakup_kobj_init/exit`; `main_attr_group` and `i18n_attr_group` define the exposed layout.
- Dependencies: heavy use of global state from `main.c` and shared helpers from `speakup.h`/`spk_priv.h` such as `spk_characters`, `spk_chartab`, `spk_set_num_var`, `spk_set_string_var`, `spk_find_msg_group`, `synth_init`, `synth_write`; protected by `speakup_info.spinlock`.
- Integration role: this is the user/kernel control plane for runtime reconfiguration; synth-specific drivers reuse `spk_var_show/store` for their own per-synth sysfs directories.
- Risks: many store paths parse ad hoc text protocols and silently reject partial lines; `spk_var_store` calls `string_unescape_any_inplace` on a `const char *` buffer after casting away const; several operations allocate with `GFP_ATOMIC` while holding the spinlock; `silent_store`/`synth_store` use `strlen(buf)` instead of `count`.
- Study notes: “reset” semantics are encoded by leading `d/D/r/R`; keymap import validates `KEY_MAP_VER` and table bounds; i18n message groups are indexed relative to each group’s `start`.

## `sources/bpf-next/drivers/accessibility/speakup/main.c`
- Purpose: core Speakup engine for console review, keyboard interception, cursor tracking, screen parsing, speech buffering policy, global defaults, and module init/exit.
- Important symbols/config: global punctuation/classification tables `spk_punc_info`, `spk_characters`, `spk_default_chars`, `spk_chartab`, `default_chartab`; keymap state `spk_key_buf`, `spk_our_keys`; notifier hooks `keyboard_notifier_block`, `vt_notifier_block`; review command dispatch `spkup_handler`; runtime vars table `spk_vars`.
- Dependencies: Linux VT/keyboard/notifier APIs, global synth abstraction (`synth`, `synth_printf`, `synth_putwc_s`, `spk_do_flush`, `speakup_thread`), selection helpers, sysfs setup in `kobjects.c`, and variable registration helpers from other Speakup code.
- Integration role: central coordinator that converts console/keyboard events into speech output and exposes common defaults consumed by all synth drivers and sysfs handlers.
- Risks: extensive shared mutable global state guarded mostly by `speakup_info.spinlock`; many long code paths inside notifier/timer context; behavior depends on screen cell interpretation and custom chartab semantics; read-all/cursor/highlight modes have intricate timer-driven state machines that are easy to regress.
- Study notes: `spkup_write` is the key speech emission filter, deciding whether to synthesize raw chars, names, punctuation, or repeat-count messages; `speakup_init` registers vars, loads keymap defaults, allocates per-console state, creates sysfs, registers notifiers, and starts the background thread.

## `sources/bpf-next/drivers/accessibility/speakup/makemapdata.c`
- Purpose: userspace code generator that scans kernel headers and Speakup key definitions to emit a `struct st_key_init init_key_data[]` table.
- Important symbols: `get_define()` parses `#define` lines into global `def_name`/`def_val`; `main()` seeds modifier keys, scans `input.h`, `input-event-codes.h`, and `spk_priv_keyinfo.h`, then prints C initializer output.
- Dependencies: local `utils.h` infrastructure (`infile`, `lc`, `key_table`, `add_key`, `find_key`, `open_input`), libc file/string helpers, environment variables `TOPDIR` and `SPKDIR`.
- Integration role: build-time tooling for transforming symbolic key names and Speakup command constants into compiled keymap metadata.
- Risks: parser is intentionally loose and fragile; it assumes simple `#define` shapes, numeric `atoi`-friendly values, and a narrow `symbol + offset` pattern for derived Speakup codes.
- Study notes: output order is hash-table traversal order, not stable source order; both legacy and UAPI input header scans are used to widen key symbol coverage.

## `sources/bpf-next/drivers/accessibility/speakup/selection.c`
- Purpose: asynchronous cut/paste bridge between Speakup review commands and console selection APIs.
- Important symbols: globals `spk_xs/spk_ys/spk_xe/spk_ye`, `spk_sel_cons`; worker structs `speakup_sel_work` and `speakup_paste_work`; public entry points `speakup_set_selection`, `speakup_cancel_selection`, `speakup_paste_selection`, `speakup_cancel_paste`.
- Dependencies: kernel workqueues, console selection helpers (`clear_selection`, `set_selection_kernel`, `paste_selection`), TTY refcount helpers, global foreground console state.
- Integration role: decouples selection/paste actions from keyboard context by scheduling work on `WORK_CPU_UNBOUND`, avoiding direct console manipulation in the hot path.
- Risks: correctness relies on careful `tty` ownership via `cmpxchg`/`xchg`, memory barriers, and cancel ordering; only one selection and one paste work item can be pending.
- Study notes: selection is validated against the current foreground console before applying, and the stored coordinates are converted from zero-based Speakup positions to one-based `tiocl_selection` fields.

## `sources/bpf-next/drivers/accessibility/speakup/serialio.c`
- Purpose: low-level UART-backed I/O implementation for synths using direct serial port access rather than the tty line-discipline path.
- Important symbols: exported `spk_serial_io_ops`; hardware setup `spk_serial_init`; IRQ handler `synth_readbuf_handler`; probe/release helpers `spk_serial_synth_probe`, `spk_serial_release`; transmit/read primitives `spk_serial_out`, `spk_serial_in`, `spk_serial_wait_for_xmitr`.
- Dependencies: `old_serial_port` table from `SERIAL_PORT_DFNS`, x86-style UART registers/macros, `speakup_info.port_tts`, synth callbacks like `read_buff_add`.
- Integration role: shared backend for multiple legacy/internal synth drivers (`acntpc`, `decpc`, `dtlk`, `keypc`, etc.) that talk to hardware ports directly.
- Risks: direct port I/O and shared IRQ usage are hardware-fragile; repeated transmitter/CTS timeouts eventually deactivate the synth; assumes a small fixed ttyS port range via `rs_table`.
- Study notes: probe validates existence by reading `UART_LSR != 0xff`; if region allocation fails, it attempts to forcibly release and reacquire the ports.

## `sources/bpf-next/drivers/accessibility/speakup/serialio.h`
- Purpose: declarations and constants for the direct-serial backend.
- Important symbols/config: `struct old_serial_port`, timeout constants `SPK_SERIAL_TIMEOUT`, `SPK_XMITR_TIMEOUT`, `SPK_CTS_TIMEOUT`, tty scan bounds `SPK_LO_TTY`/`SPK_HI_TTY`, `NUM_DISABLE_TIMEOUTS`, and `spk_serial_tx_busy()`.
- Dependencies: Linux serial headers and `speakup_info.port_tts`.
- Integration role: shared ABI between `serialio.c` and synth drivers that use `spk_serial_io_ops`.
- Risks: comment explicitly calls the driver “broken”; `spk_serial_tx_busy()` hardwires register access through global port state.
- Study notes: this file carries hardware-facing policy knobs more than abstract interfaces.

## `sources/bpf-next/drivers/accessibility/speakup/speakup.h`
- Purpose: primary public Speakup header for common constants, macros, globals, and cross-file function declarations.
- Important symbols/config: versioning (`SPEAKUP_VERSION`, `KEY_MAP_VER`), chartab bit flags (`SYNTH_OK`, `ALPHA`, `PUNC`, `B_WDLM`, etc.), convenience tests `IS_WDLM/IS_CHAR/IS_TYPE`, exported runtime globals (`synth`, `spk_characters`, `spk_chartab`, `spk_key_buf`, `spk_unprocessed_sound`), and major service APIs.
- Dependencies: `spk_types.h` and `i18n.h`.
- Integration role: contract surface tying core engine, sysfs code, fake keyboard support, selection, and synth drivers together.
- Risks: exposes many mutable globals, so layering is weak; macros assume 8-bit indexing into `spk_chartab`, which matters for non-Latin-1 handling.
- Study notes: synth drivers rely on `spk_var_show/store` plus shared global strings like `spk_str_caps_start/stop`.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_acnt.h`
- Purpose: Accent-PC-specific hardware/status definitions.
- Important symbols: `SYNTH_IO_EXTENT`, `SYNTH_CLEAR`, readable/writable status bits, and returned status characters such as `SYNTH_QUIET`, `SYNTH_FULL`, `SYNTH_ALMOST_EMPTY`, `SYNTH_SPEAKING`.
- Dependencies: consumed by Accent synth drivers.
- Integration role: narrows raw port protocol details into named constants used by `speakup_acntpc.c` and related code.
- Risks: protocol meaning is encoded as single-byte literals and bit masks; callers must know which port yields which status byte.
- Study notes: this file is purely device-protocol metadata.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_acntpc.c`
- Purpose: driver for the internal Accent PC synthesizer using direct port probing and `spk_serial_io_ops`.
- Important symbols/config: `synth_acntpc` definition; per-synth vars table (`caps_start/stop`, `rate`, `pitch`, `vol`, `tone`, `direct`); custom `synth_immediate`, `do_catch_up`, `synth_flush`, and `synth_probe`; sysfs attribute group named `acntpc`.
- Dependencies: `serialio.h`, shared var/sysfs helpers, port reservation helpers, `speakup_info.port_tts`, Accent-specific status bits from `speakup_acnt.h`.
- Integration role: plugs one concrete hardware synth into the generic Speakup synth registry via `module_spk_synth`.
- Risks: busy-wait I/O loops, manual probing over a tiny fixed port list, and region stealing behavior if the port is already reserved; `do_catch_up` runs under mixed spinlock/scheduler control and depends on synth fullness polling.
- Study notes: unlike tty-backed synths, this driver manages both port control and timing itself; `module_param_hw_named(port, ...)` allows forcing the base I/O port.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_acntsa.c`
- Purpose: driver for the Accent-SA serial synthesizer using tty line-discipline transport.
- Important symbols/config: `synth_acntsa`; vars very similar to `acntpc` but tty-backed; custom `synth_probe` sends `"\033=R\r"` after successful tty probe; sysfs group name `acntsa`.
- Dependencies: `spk_ttyio_ops`, `spk_ttyio_synth_probe/release`, `spk_do_catch_up`, shared var/sysfs code.
- Integration role: tty-backed variant of the Accent family, reusing most generic transport logic and only adding probe-time device initialization.
- Risks: probe marks `alive` based on `failed` after issuing an immediate command; serial device behavior is assumed to accept the reset string without further validation.
- Study notes: this is structurally the “thin” synth-driver template: vars + metadata + minimal probe specialization.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_apollo.c`
- Purpose: driver for Apollo II synthesizers over tty transport, with a custom catch-up loop.
- Important symbols/config: `synth_apollo`; vars include `voice` and `lang`; `do_catch_up` toggles RTS via `tiocmset` if output stalls; sysfs group `apollo`.
- Dependencies: `spk_ttyio_ops`, UART modem-control constants, shared synth buffer/var infrastructure.
- Integration role: integrates Apollo-specific command syntax and pacing while still depending on the generic tty line discipline.
- Risks: catch-up loop peeks then writes before consuming the buffer, so retries depend on the same character remaining queued; hardware-flow fallback via RTS toggling is Apollo-specific and timing-sensitive.
- Study notes: this file is one of the few tty-backed drivers that overrides `spk_do_catch_up` with custom pacing logic.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_audptr.c`
- Purpose: driver for Audapter synthesizers.
- Important symbols/config: `synth_audptr`; vars include `punct`; custom `synth_flush` sends `SYNTH_CLEAR` via `send_xchar` then `PROCSPEECH`; `synth_version` actively queries `"\x05[Q]"` and logs the returned ID.
- Dependencies: tty transport ops, blocking input via `synth_in`, shared sysfs/var helpers.
- Integration role: standard tty-backed synth with a richer probe that interrogates firmware.
- Risks: `synth_probe` returns `0` unconditionally even if `spk_ttyio_synth_probe` failed, while separately setting `alive`; that can hide probe failure from module init logic.
- Study notes: the version-query path is a good example of synth-specific immediate command/response handling.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_bns.c`
- Purpose: driver for Braille ’N Speak synthesizers.
- Important symbols/config: `synth_bns`; simple vars for rate/pitch/vol/tone/direct; standard tty transport and generic catch-up/flush behavior; sysfs group `bns`.
- Dependencies: `spk_ttyio_ops`, shared sysfs/var code.
- Integration role: near-minimal synth registration using the common tty infrastructure.
- Risks: no synth-specific validation or interrogation beyond generic tty probe.
- Study notes: useful baseline for comparing how much logic most synth modules avoid by leaning on the shared backend.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_decext.c`
- Purpose: driver for DECtalk External synthesizers.
- Important symbols/config: `synth_decext` with `SF_DEC`; vars include `inflection`, `punct`, `voice`; `read_buff_add` tracks XOFF/fullness in `last_char`; `do_catch_up` preserves DEC command escape state with `in_escape`; `synth_flush` emits `"\033P;10z\033\\"`.
- Dependencies: tty transport ops, shared buffer/var helpers, DEC-specific punctuation behavior in core code via `SF_DEC`.
- Integration role: DEC family driver that feeds control/status from incoming bytes back into output pacing and flush semantics.
- Risks: fullness is inferred from a single volatile `last_char`; escape-state tracking is local and can desynchronize if reads/writes are lost; flush depends on device-specific escape sequence correctness.
- Study notes: `SF_DEC` is consumed by core speech formatting to avoid spelling punctuation inside DEC alpha strings.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_decpc.c`
- Purpose: driver for DECtalk PC internal hardware using a bespoke DMA/command protocol, not normal tty I/O.
- Important symbols/config: large command/status constant block; `synth_dec_pc`; low-level helpers `dt_getstatus`, `dt_sendcmd`, `dt_waitbit`, `dt_wait_dma`, `dt_ctrl`, `dt_sendchar`, `testkernel`; custom `synth_flush` and `do_catch_up`.
- Dependencies: direct I/O port access, region reservation, `spk_serial_io_ops` only as shared metadata, shared synth buffer/var code.
- Integration role: deepest hardware-specific driver in this subset, translating Speakup’s character stream into DECtalk PC command/DMA transactions.
- Risks: complex state machine around `dma_state`, `STAT_*`, and `is_flushing`; probing depends on “kernel code loaded” status and fixed port candidates; many micro-delays and polling loops can fail silently under emulation or hardware variance.
- Study notes: unlike external DECtalk, this driver does its own transport protocol and does not use tty line discipline despite reusing DEC-style speech command strings.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_dectlk.c`
- Purpose: driver for DECtalk Express synthesizers with indexing support and explicit flush/XON/XOFF handling.
- Important symbols/config: `synth_dectlk`; voice/pitch/inflection vars plus `default_pitch`/`default_vol` arrays; incoming-byte parser `read_buff_add`; index retrieval `get_index`; wait queue `flush`; `soft` state `xoff`, `in_escape`, `is_flushing`.
- Dependencies: tty transport ops, shared buffer/var helpers, read-all indexing in core code via `indexing.command = "[:in re %d ] "`.
- Integration role: richer DEC-family driver that supports asynchronous flush acknowledgement and sentence indexing, enabling `read_all_doc` behavior in `main.c`.
- Risks: flushing uses separate `flush_lock` and wait queue coordination on control byte `0x01`; missed control bytes can stall or desynchronize flush behavior; index parsing accumulates digit streams in-band.
- Study notes: core `VOICE` handling can reset default pitch/vol via the arrays attached here.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_dtlk.c`
- Purpose: driver for DoubleTalk PC internal synthesizers using direct port I/O plus firmware interrogation.
- Important symbols/config: `synth_dtlk`; status helpers `synth_readable/writable/full`; output helper `spk_out`; `synth_interrogate` decodes a returned `struct synth_settings`; custom `synth_probe` searches fixed LPC-style port bases.
- Dependencies: `serialio.h`, `speakup_dtlk.h`, shared var/sysfs helpers, direct inb/outb access.
- Integration role: hardware-specific internal-synth module with indexing support (`"\x01%di"`).
- Risks: hard-coded port signatures and polling loops; `synth_interrogate` trusts returned layout boundaries; probe can leave little diagnostic context besides the expected magic values.
- Study notes: unlike many other drivers, this one extracts and logs ROM version and serial number from the device.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_dtlk.h`
- Purpose: DoubleTalk/LiteTalk device protocol definitions plus returned settings layout.
- Important symbols: status bits `TTS_READABLE`, `TTS_WRITABLE`, `TTS_ALMOST_FULL`, etc.; `struct synth_settings`.
- Dependencies: included by `speakup_dtlk.c` and `speakup_ltlk.c`.
- Integration role: shared hardware contract for DoubleTalk-family drivers.
- Risks: `struct synth_settings` is filled manually from device bytes, so field interpretation must stay aligned with firmware behavior.
- Study notes: `has_indexing` exists in the struct but the probe path shown does not populate it explicitly.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_dummy.c`
- Purpose: dummy/text-console synth mainly for testing or simple text output paths.
- Important symbols/config: `synth_dummy`; vars include human-readable command strings like `"RATE %d\n"`; `read_buff_add` just logs incoming bytes; uses `spk_do_catch_up_unicode`.
- Dependencies: tty transport ops and shared sysfs/var code.
- Integration role: reference/no-op synth that exercises generic Speakup plumbing without hardware-specific protocol complexity.
- Risks: logging every incoming character can be noisy; protocol is not compatible with real hardware, so usefulness is mostly for debugging.
- Study notes: this is the clearest example of a synth configured for Unicode output through the generic catch-up path.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_keypc.c`
- Purpose: driver for the Keynote Gold PC internal synthesizer.
- Important symbols/config: `synth_keypc`; small vars set (`caps`, `rate`, `pitch`, `direct`); status helpers `synth_writable/full`; `oops()` dumps four status bytes on timeout; custom `synth_immediate`, `do_catch_up`, `synth_flush`, `synth_probe`.
- Dependencies: direct port probing/reservation, shared var/sysfs code.
- Integration role: another direct-hardware synth module with its own port signature and pacing model.
- Risks: probe only checks for input byte `0x80`; timeout behavior in output loops can abort speech entirely; `full` and `writable` semantics are device-specific and polled with fixed delays.
- Study notes: `module_param_hw_named(port, ...)` supports forced I/O base override.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_ltlk.c`
- Purpose: driver for LiteTalk/DoubleTalk LT synthesizers over tty transport.
- Important symbols/config: `synth_ltlk`; vars mirror DoubleTalk-family settings; `synth_interrogate` sends `"\x18\x01?"` and logs ROM version; indexing enabled with `"\x01%di"`.
- Dependencies: `speakup_dtlk.h` for protocol knowledge, tty transport ops, shared var/sysfs helpers.
- Integration role: tty-backed sibling of `speakup_dtlk.c`, retaining the DoubleTalk command language while using generic serial transport.
- Risks: interrogation reads a fixed 50-byte buffer synchronously; failure handling is minimal beyond `spk_ttyio_synth_probe`.
- Study notes: this file shows how one protocol family spans both internal-port and tty-backed devices with shared command strings.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_soft.c`
- Purpose: exposes Speakup output to userspace software synthesizers via `/dev/softsynth` and `/dev/softsynthu`.
- Important symbols/config: `synth_soft`; misc devices `synth_device`/`synthu_device`; read path `softsynthx_read` with ASCII vs UTF-8 modes; write path stores returned index in `last_index`; `softsynth_adjust` maps core `PUNC_LEVEL` changes onto synth-local `PUNCT`.
- Dependencies: miscdevice and poll APIs, shared speech buffer and wait queue `speakup_event`, generic var/sysfs layer.
- Integration role: bridge from kernel screen-review logic to userland TTS daemons; unlike hardware synths, it has no transport ops and treats userspace readers as the synth consumer.
- Risks: global `init_pos` and `last_index` make state process-shared; opening the device flips `alive` and excludes concurrent readers; read path intermixes init-string emission with buffered speech and flush byte `0x18`.
- Study notes: `/dev/softsynthu` emits UTF-8 encoded `u16` characters, while `/dev/softsynth` strips non-Latin-1 via `synth_buffer_skip_nonlatin1()`.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_spkout.c`
- Purpose: driver for Speak Out synthesizers.
- Important symbols/config: `synth_spkout`; vars include `punct`; custom `synth_flush` uses `flush_buffer` plus `send_xchar(SYNTH_CLEAR)`; indexing command `"\x05[%c"`.
- Dependencies: tty transport ops and shared var/sysfs helpers.
- Integration role: standard tty-backed synth with a slightly custom flush path and indexing support.
- Risks: `module_param_named(vol, vars[PITCH_ID].u.n.default_val, ...)` appears to bind the `vol` module parameter to the pitch default slot, likely a bug.
- Study notes: this file is otherwise structurally conventional and mostly data-driven.

## `sources/bpf-next/drivers/accessibility/speakup/speakup_txprt.c`
- Purpose: driver for Transport synthesizers.
- Important symbols/config: `synth_txprt`; basic vars for rate/pitch/vol/tone/direct; uses generic tty transport and catch-up; sysfs group `txprt`.
- Dependencies: shared var/sysfs layer and `spk_ttyio_ops`.
- Integration role: minimal synth registration for a serial device speaking simple command sequences.
- Risks: no synth-specific probe validation or flush specialization beyond generic helpers.
- Study notes: another good “template” driver to compare with more complex DEC/DoubleTalk implementations.

## `sources/bpf-next/drivers/accessibility/speakup/speakupmap.map`
- Purpose: source keymap describing Speakup command bindings in a textual DSL.
- Important symbols/config: binds keypad, function keys, and `spk` modifier combos to command names like `say_word`, `speakup_goto`, `toggle_cursoring`, `read_all_doc`, plus variable increment/decrement pseudo-commands like `vol_inc`.
- Dependencies: consumed by keymap tooling/generated data, and aligned with command constants in `spk_priv_keyinfo.h` and handlers in `main.c`.
- Integration role: declarative default review-command layout that becomes the compiled `spk_key_defaults` table.
- Risks: correctness depends on exact symbolic naming consistency across map, generator, and command enums.
- Study notes: “double” and `ctrl spk` forms map to alternate command layers; keypad and letter-driven bindings coexist.

## `sources/bpf-next/drivers/accessibility/speakup/spk_priv.h`
- Purpose: semi-private shared header for core/synth implementation details.
- Important symbols/config: defaulting macros (`SYNTH_START`, `SYNTH_CHECK`), transport/probe prototypes, shared speech-buffer APIs, `synth_printf`, synth registry helpers, and exported globals `speakup_info`, `synth_time_vars`, `spk_serial_io_ops`, `spk_ttyio_ops`.
- Dependencies: `spk_types.h`, `spk_priv_keyinfo.h`.
- Integration role: implementation-facing contract used by the core engine and synth drivers; complements the more public `speakup.h`.
- Risks: broad surface area encourages tight coupling; many drivers depend directly on global mutable state and transport backends through this header.
- Study notes: `SYNTH_CHECK` is used as a simple check value in synth descriptors, not as a versioned ABI.

## `sources/bpf-next/drivers/accessibility/speakup/spk_priv_keyinfo.h`
- Purpose: defines Speakup internal command IDs and variable-adjustment pseudo-key codes.
- Important symbols/config: command constants `SPEAKUP_GOTO` through `READ_ALL_DOC`, `SPKUP_MAX_FUNC`, modifier sentinel `SPK_KEY`, edit-bit range markers, `VAR_START`, and increment/decrement key codes for numeric vars (`RATE_DEC`, `VOL_INC`, etc.).
- Dependencies: consumed by keymap generation/parsing and by `main.c` dispatch tables.
- Integration role: numeric ABI between textual keymap definitions, generated key tables, and runtime command handlers.
- Risks: ordering is semantically significant: `spkup_handler[]` in `main.c` and variable increment logic both depend on this exact sequence.
- Study notes: comments explicitly require dec/inc codes to stay adjacent and enum order to match variable IDs.

## `sources/bpf-next/drivers/accessibility/speakup/spk_ttyio.c`
- Purpose: generic tty line-discipline transport for synths attached as serial/tty devices.
- Important symbols/config: `spk_ttyio_ldisc_ops` (`N_SPEAKUP`), per-device `spk_ldisc_data`, exported `spk_ttyio_ops`, probe/release helpers `spk_ttyio_synth_probe/release`, immediate output helper `spk_ttyio_synth_immediate`, and ldisc registration functions.
- Dependencies: tty core, line-discipline APIs, `speakup_event`, shared synth abstraction and buffering.
- Integration role: reusable transport backend for most external synth drivers, converting tty read/write semantics into the `spk_io_ops` interface.
- Risks: global `speakup_tty` handshake is serialized with a mutex but still relies on a narrow open-time identity check; receive path only buffers one byte when `read_buff_add` is absent, so consumers must keep up; hardware flow control is force-enabled opportunistically and may fail silently.
- Study notes: `get_dev_to_use` prefers `dev_name` over numeric `ser`; Unicode-capable output exists via `synth_out_unicode`, while input uses completion-based handoff from the line discipline.
