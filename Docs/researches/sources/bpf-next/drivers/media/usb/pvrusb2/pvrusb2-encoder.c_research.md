# Research: sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-encoder.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/pvrusb2/pvrusb2-encoder.c`
**Purpose:** Low-level command transport and configuration logic for the CX23416 MPEG encoder used by pvrusb2 devices. **Key symbols/config:** mailbox constants `IVTV_MBOX_*`, `MBOX_BASE`, transport helpers `pvr2_encoder_write_words()`, `pvr2_encoder_read_words()`, command executor `pvr2_encoder_cmd()`, and high-level `pvr2_encoder_configure()/start()/stop()/adjust()`. **Deps/integration:** uses FX2 USB command transport, cx2341x helper logic, hardware register writes, and pvrusb2 hardware state; this is the core of MPEG encoder control. **Risks:** protocol is highly magic and firmware-sensitive, retry/recovery logic is complex, and encoder failure flips persistent state bits like `state_encoder_ok`. **Study notes:** the extensive comments document the mailbox protocol and are the best guide to how the encoder firmware is driven.
