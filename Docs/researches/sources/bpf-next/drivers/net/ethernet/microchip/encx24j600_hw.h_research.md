# Research: sources/bpf-next/drivers/net/ethernet/microchip/encx24j600_hw.h

Source group: `group-002589-3bb7bf3e4667`
Grouped report: `Docs/researches/groups/group-002589-3bb7bf3e4667_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/encx24j600_hw.h`
- Purpose: Hardware contract header for ENCX24J600/ENC424J600-class parts. It defines SPI opcodes, banked/unbanked register numbers, bitfields, PHY registers, SRAM sizing constants, and the RX status vector layout.
- Important symbols/config: `struct encx24j600_context` wraps `spi`, `regmap`, `phymap`, a mutex, and current bank; register helpers like `BANK_SELECT()`, `RCR()`, `WCR()`, `BFS()`, `BFC()` encode command formats; `struct rsv` plus `RSV_GETBIT()` describe RX completion metadata; `ENCX24J600_DEV_ID`, `MAX_FRAMELEN`, `SRAM_SIZE`, `PHANA_DEFAULT` are key initialization constants.
- Dependencies: Requires SPI/regmap infrastructure and exports prototypes for `devm_regmap_init_encx24j600()` plus raw SPI read/write helpers that the C driver expects to exist elsewhere.
- Integration role: This header is the only visible source of register addresses and bit meanings used throughout `encx24j600.c`; it also encodes ABI-like layout constraints for `struct rsv` and descriptor/status interpretation.
- Risks: Many values are magic constants from the datasheet/errata, so mistakes here would corrupt all driver behavior; there are overlapping sizing constants (`ENC_SRAM_SIZE` in C file vs `SRAM_SIZE` here) that must stay consistent; the RX buffer comments mention one chip variant while the driver names another, so readers should verify part-family assumptions carefully.
- Study notes: Group the file mentally into opcode encoding, bank/register maps, register bits, PHY bits, and RX status decoding. The driver frequently subtracts/compares against `SRAM_SIZE`, `ENC_RX_BUF_START`, and `MAX_FRAMELEN`, so those constants are worth memorizing.
