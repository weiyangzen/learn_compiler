# Research: sources/bpf-next/drivers/net/wireless/ath/ath5k/desc.c

Source group: `group-002746-d6bdfd0402b2`
Grouped report: `Docs/researches/groups/group-002746-d6bdfd0402b2_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/desc.c`
- Purpose: version-specific DMA descriptor programming and completion parsing for AR5210/5211 vs AR5212-class hardware.
- Important symbols: `ath5k_hw_setup_2word_tx_desc()` and `ath5k_hw_setup_4word_tx_desc()` build TX control descriptors; both explicitly reject zero retry counts and zero rates because zero rate can make hardware emit continuous noise. `ath5k_hw_setup_mrr_tx_desc()` fills AR5212 retry series 1..3. `ath5k_hw_proc_2word_tx_status()` / `ath5k_hw_proc_4word_tx_status()` extract transmit completion state into `struct ath5k_tx_status`. `ath5k_hw_setup_rx_desc()` initializes RX descriptors, and `ath5k_hw_proc_5210_rx_status()` / `ath5k_hw_proc_5212_rx_status()` decode RX completions. `ath5k_hw_init_desc_functions()` binds the correct function pointers into `struct ath5k_hw`.
- Dependencies: relies on the packed ABI definitions in `desc.h`, register field helpers from `ath5k.h`, and hardware-version fields initialized earlier in attach.
- Integration role: this is the hardware ABI layer that `base.c` uses indirectly via function pointers while staying mostly chip-version agnostic.
- Risks: heavy dependence on correct bitfield constants and subtle chip-version differences; TX setup subtracts software-added padding before writing frame length, so mismatch with `base.c` padding rules would corrupt DMA semantics; MRR setup returning `1` for AR5212 success is unusual and worth remembering when auditing callers.
- Study notes: this file is best read alongside `desc.h`; together they define the descriptor ABI and the software/hardware contract for every RX/TX operation.
