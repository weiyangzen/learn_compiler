# Research: sources/bpf-next/sound/pci/mixart/mixart_core.c

Source group: `group-004252-5e210d130ed3`
Grouped report: `Docs/researches/groups/group-004252-5e210d130ed3_research.md`

## `sources/bpf-next/sound/pci/mixart/mixart_core.c`
- Purpose: low-level mailbox transport and IRQ handling between the host driver and miXart embedded firmware.
- Important symbols/configuration: message frame constants (`MSG_TYPE_*`, `MSG_DESCRIPTOR_SIZE`, `MSG_TIMEOUT_JIFFIES`); helpers `retrieve_msg_frame()`, `get_msg()`, `send_msg()`; exported send APIs `snd_mixart_send_msg*()`; IRQ handlers `snd_mixart_interrupt()` and `snd_mixart_threaded_irq()`.
- Dependencies: BAR access macros from `mixart_hwdep.h`, message IDs/structs from `mixart_core.h`, manager synchronization from `mixart.h`, ALSA for period callbacks.
- Integration role: every higher-level control path in `mixart.c`, `mixart_hwdep.c`, and `mixart_mixer.c` goes through this file to talk to firmware; threaded IRQ also translates timer notifications into ALSA `snd_pcm_period_elapsed()` calls.
- Data handling: descriptors and payloads are stored in shared mailbox RAM; responses are endian-swapped on little-endian hosts; nonblocking command responses are drained through a local FIFO and `snd_mixart_process_msg()`.
- Concurrency model: `mgr->msg_lock` serializes request/response mailbox use, `mgr->lock` serializes threaded interrupt processing, and `pending_event` plus `msg_sleep` implement one outstanding blocking wait.
- Risks: only one blocking message/notification may be pending at a time by design; FIFO overflow checks for `msg_fifo` are not visible; payload copy in `send_msg()` assumes 4-byte alignment and size multiple-of-4; message demultiplexing relies on exact firmware behavior.
- Study notes: the timer notification path in `snd_mixart_threaded_irq()` is the key runtime loop for PCM progress accounting.
