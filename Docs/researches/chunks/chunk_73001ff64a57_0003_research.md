# Chunk Research: chunk_73001ff64a57_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_sh_mask.h`  
Line range: 7464-9948

## Scope

This chunk is the final section of a generated AMD DCE 6.0 register field mask/shift header. It contains only C preprocessor constants and the closing `#endif` for the include guard opened earlier in the file. There are no functions, structs, enums, inline helpers, runtime branches, or storage definitions in this range.

The exported API surface is a large set of `#define` symbols using the pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Consumers use these constants with separately defined register addresses, typically to compose read-modify-write values, extract hardware status fields, or program bitfields in display-engine registers.

## Register Families And API Surface

Lines 7464-7498 finish HDMI packet/infoframe field definitions. The chunk begins inside `HDMI_INFOFRAME_CONTROL0`, so the corresponding earlier `HDMI_AUDIO_INFO_*` and `HDMI_AVI_INFO_CONT_MASK` definitions are outside this chunk. Visible HDMI APIs cover AVI/MPEG infoframe send/continuous bits, infoframe line fields, HDMI status bits for active AVMUTE and packet errors, and VBI packet controls for GC, ISRC, ACP, and null packet sends.

Lines 7499-7578 define debug, input color, keying, line-buffer, and light-sleep fields. `IDDCCIF*_DBG_DCCIF_*`, `LB_DEBUG*`, `LB_TEST_DEBUG_*`, and `LIGHT_SLEEP_CNTL` expose diagnostic and power gating bits. `INPUT_CSC_*`, `INPUT_CSC_CONTROL`, and `INPUT_GAMMA_CONTROL` define input color-space conversion matrix fields and graphics/overlay color pipeline mode fields. `KEY_CONTROL` and `KEY_RANGE_*` define overlay/graphics keying modes and per-channel key ranges.

Lines 7579-7666 cover low-power tiling, LVDS, and LVTMA panel power sequencing. `LOW_POWER_TILING_CONTROL` exposes tile layout fields such as pipe count, bank count, row size, and rows per channel. `LVDS_DATA_CNTL` controls 24-bit formatting, second-channel sync/data-enable fields, and LVDS polarity. `LVTMA_PWRSEQ_*` defines enable/target state, DIGON/SYNCEN/BLON override and polarity bits, power-up/down delays, ref dividers, and readback state fields.

Lines 7667-7778 cover master communication, master update, MC/DC nack status, MCIF policy, and time-base dividers. `MASTER_COMM_*` and `SLAVE_COMM_*` later in the chunk expose byte-wide command/data mailboxes and interrupt/control bits. `MASTER_UPDATE_*` provides update locking and update mode fields. `MC_DC_INTERFACE_NACK_STATUS` exposes DMIF, MCIF, and VIP nack occurrence/clear fields. `MCIF_CONTROL`, `MCIF_MEM_CONTROL`, `MCIF_VMID`, and `MCIF_WRITE_COMBINE_CONTROL` configure memory-client behavior, address translation, cache policy, VMIDs, write combining, urgent levels, and latency counters. `MICROSECOND_TIME_BASE_DIV` and `MILLISECOND_TIME_BASE_DIV` define clock source and divider fields.

Lines 7779-8020 are dominated by `MVP_*` masks. These fields cover multi-view or multi-GPU video path control: AFR flip FIFO control, black keyer values, mixer/channel/rate control, DVOCNTL muxing, flow control, CRC enable/masks/results, extensive debug readbacks, FIFO status/overflow/underflow interrupt state, flip line insertion, in-band capability, receive counters, slave status, and test-debug index/data access.

Lines 8021-8162 cover output CSC and overlay plane programming. `OUTPUT_CSC_*` and `OUTPUT_CSC_CONTROL` mirror the input CSC style for output conversion coefficients and selection. `OUT_ROUND_CONTROL` controls rounding truncation depth. `OVL_*` masks describe overlay enable, pitch, start/end geometry, surface addresses and high-address registers, in-use surface address readbacks, swap control, update locking/pending/taken state, double-buffer behavior, stereosync flip fields, DFQ control/status, and edge-pixel controls via `OVLSCL_EDGE_PIXEL_CNTL`.

Lines 8163-8300 cover PHY AUX, display pipes, pixel-clock resync, and pipe power gating. `PHY_AUX_CNTL` exposes AUX clock delay, reset, and force bits. `PIPE0_*` through `PIPE5_*` repeat the same field model for six pipes: arbitration efficiency weight, DMIF buffer allocation/completion, max requests, power-gate enable/config, and power FSM/readback status. `PIXCLK0_RESYNC_CNTL` through `PIXCLK2_RESYNC_CNTL` define resync enable and deep-color control fields.

Lines 8301-8446 define PLL configuration fields. `PLL_ANALOG`, `PLL_CNTL`, `PLL_DEBUG_CNTL`, `PLL_DISPCLK_DTO_CNTL`, `PLL_DS_CNTL`, `PLL_FB_DIV`, `PLL_IDCLK_CNTL`, `PLL_POST_DIV`, `PLL_REF_DIV`, `PLL_SS_*`, `PLL_UNLOCK_DETECT_CNTL`, `PLL_UPDATE_*`, and `PLL_VREG_CNTL` expose reset/powerdown/lock status, calibration, reference source selection, feedback/post/reference dividers, display clock DTO update handshakes, spread-spectrum controls, unlock detection, and analog/vreg settings.

Lines 8447-8652 cover graphics/overlay prescale and regamma programming. `PRESCALE_*` defines bypass/sign/select bits and per-channel bias/scale pairs for graphics RGB and overlay Y/Cb/Cr. `REGAMMA_CNTLA_*` and `REGAMMA_CNTLB_*` define two parallel region tables: region start/end, base/slope, linear slope, LUT offsets, and segment counts for regions 0-15. `REGAMMA_CONTROL`, `REGAMMA_LUT_DATA`, `REGAMMA_LUT_INDEX`, and `REGAMMA_LUT_WRITE_EN_MASK` expose mode selection and indexed LUT writes.

Lines 8653-8742 cover scaler control. `SCL_SCALER_ENABLE`, `SCL_ALU_CONTROL`, `SCL_BYPASS_CONTROL`, `SCL_COEF_RAM_*`, `SCL_F_SHARP_CONTROL`, horizontal/vertical filter controls, scale ratios, mode-change detection/masking, debug access, update lock/pending/taken bits, and vertical filter initialization fields are defined. The horizontal filter init fields are completed at the end of the chunk in lines 9935-9945.

Lines 8743-8786 define legacy sequencer/VGA sequencer-style masks (`SEQ00` through `SEQ04`, plus `SEQ8_DATA` and `SEQ8_IDX`). These expose reset, dot clock, font/map mask, character map, memory mode, chain, odd/even, and index/data fields.

Lines 8787-9012 cover sink descriptions, slave communication, symbol clocks, and TMDS. `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` provide raw byte fields. `SLAVE_COMM_*` mirrors the master mailbox layout and has interrupt plus interrupt-mask control. `SYMCLKA_CLOCK_ENABLE` through `SYMCLKF_CLOCK_ENABLE` expose symbol-clock enable, force, and force-source selection for links A-F. `TMDS_*` masks cover color format, pixel encoding, sync/control character generation, DC balancing, debug/readback, stereosync selector, and sync character patterns.

Lines 9013-9386 cover UNIPHY and link PHY control. The visible API includes AB/CD/EF test pattern generator controls and seeds, angular BIST, channel crossbar, data synchronization, per-link impedance calibration for links A-F plus period and PSW pairs, link enable/invert/stagger controls, UNIPHY PLL programming, power controls, test output, soft reset for DSYNC A-F, and transmitter voltage/pre-emphasis/output controls.

Lines 9387-9638 cover VGA PLLs, VGA legacy display state, and viewport geometry. `VGA25_PPLL_*`, `VGA28_PPLL_*`, and `VGA41_PPLL_*` expose analog, feedback divider, post divider, and ref divider fields for three VGA PLL instances. `VGA_*` masks cover cache policy, readback/debug, display buffer surface addresses, HDP/reset behavior, interrupts/status, main timing/readback control, memory base/page addresses, mode/render/sequencer reset controls, source select, surface pitch select, and test control. `VIEWPORT_SIZE` and `VIEWPORT_START` define 14-bit width/height and X/Y start fields.

Lines 9639-9852 define XDMA control/status fields. `XDMA_CLOCK_GATING_CNTL`, `XDMA_IF_BIF_STATUS`, and `XDMA_INTERRUPT` expose clock gating, BIF error status/clear, master memory urgent/underflow interrupts, and slave read urgent interrupts. `XDMA_LOCAL_SURFACE_TILING*`, memory/PCIe client config, memory power, master and slave enables/resets/status, local and remote address fields, pitch/height/read-command fields, nack status, urgent/stall controls, latency counters, writeback rate control, and debug access fields are all exposed.

Lines 9854-9945 are a visibly appended block with comment headers and tab-aligned shifts. It adds or restates generic display controller fields: `DATA_FORMAT`, `DC_LB_MEMORY_SPLIT`, `DC_LB_MEM_SIZE`, `SCL_TAP_CONTROL`, `INT_MASK`, `PRIORITY_A_CNT`, `PRIORITY_B_CNT`, `VLINE_STATUS`, `VBLANK_STATUS`, and horizontal scaler filter initialization for RGB/luma and chroma.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control-flow element is the final `#endif` on line 9948, which closes the header guard defined before this chunk.

The operational control flow is indirect and lives in consumers:

1. A driver includes this header together with a register offset header.
2. The driver reads or prepares a 32-bit register value.
3. It clears a field with `<FIELD>_MASK`, shifts an input value by `<FIELD>__SHIFT`, and ORs the result into the register value.
4. For status paths, the driver masks and shifts readback data to interpret hardware state.

Because this file defines only bit layout constants, sequencing requirements such as update locks, pending/taken handshakes, FIFO resets, interrupt acks, PLL resets, power-gate transitions, and LUT programming order are implied by field names but not enforced here.

## State Represented

The chunk maps many hardware state machines and data paths:

- Link/packet state: HDMI infoframes, VBI packets, TMDS symbol/control generation, UNIPHY link/PLL/impedance calibration, symbol-clock enables, and LVDS/LVTMA panel sequencing.
- Color pipeline state: input and output CSC matrices, input gamma, graphics/overlay prescale, regamma region/LUT configuration, output rounding, keying, overlay plane geometry and surfaces, and scaler coefficients/filter parameters.
- Memory/display fetch state: MCIF cache/VMID/write-combine behavior, pipe DMIF buffer allocation, low-power tiling, line-buffer memory split/size, priority marks, viewport geometry, and XDMA local/remote surfaces.
- Synchronization and update state: master update locks, scaler and overlay update pending/taken/lock bits, vline/vblank status and interrupt masks, PLL DTO update handshakes, AFR flip FIFO state, and stereosync fields.
- Debug/test/readback state: multiple `*_TEST_DEBUG_INDEX`, `*_TEST_DEBUG_DATA`, raw `*_DEBUG*` fields, CRC controls/results, BIST/test pattern controls, and VGA/XDMA status/debug readbacks.
- Power/reset state: light sleep, memory shutdown, pipe power gates/status, VGA and XDMA resets, PLL reset/powerdown/lock, UNIPHY soft resets, and LVTMA power sequence target/readback state.

No software state is allocated in this header; all state is encoded as constants that describe hardware register bit positions.

## Dependencies

This chunk depends on the header guard and license/comments located earlier in the file. The first macro in the requested range is not the first field of `HDMI_INFOFRAME_CONTROL0`, so the line range depends on prior chunk context for the complete HDMI infoframe field group.

Functional consumers depend on matching register-address definitions elsewhere, most likely the companion DCE 6.0 register offset header in the same generated AMD ASIC register include tree. These masks alone do not identify MMIO addresses.

The macros assume Linux/DRM C preprocessor use and 32-bit register operations. Mask constants commonly use the `L` suffix, but a few visible constants do not, for example `HDMI_VBI_PACKET_CONTROL__HDMI_ACP_SEND_MASK 0x1000` and `__SHIFT 0xc`; consumers must tolerate both suffixed and unsuffixed integer constants.

The constants are hardware-contract data. They implicitly depend on AMD DCE 6.0 register layout stability and on all same-name field masks/shifts staying synchronized with generated register offset headers and any higher-level DCE programming code.

## Risks And Edge Cases

The range starts mid-register group at `HDMI_INFOFRAME_CONTROL0__HDMI_AVI_INFO_CONT__SHIFT`. Any per-chunk merge or review that treats this slice as independent could miss the paired mask at line 7463 and the audio info fields immediately above the slice.

Several fields include `MASK_MASK` in the macro name, such as interrupt-mask fields and CRC mask fields. This is intentional generated naming for a hardware field named `*_MASK`, but it can look like duplication and is easy to mishandle in ad hoc macro parsers.

The appended block from lines 9854-9945 uses a different formatting style with comment section headers and tabbed indentation, unlike the generated run before it. That does not change semantics, but it indicates this tail may have been manually added or generated by a different path. Regeneration tools or style-normalizers could accidentally drop or reorder these definitions.

Some field groups represent destructive or handshake-sensitive hardware actions, such as nack clears, interrupt ACKs, FIFO resets, PLL resets, update requests, power gates, and indexed LUT/coef RAM writes. The header cannot encode write-one-to-clear, polling, ordering, or safe update windows; incorrect consumer sequencing can cause display glitches, missed interrupts, bad PLL programming, or stale LUT/scaler state even when masks are numerically correct.

Duplicated families are easy to confuse. Examples include `PIPE0_*` through `PIPE5_*`, `SYMCLKA_*` through `SYMCLKF_*`, `UNIPHY_IMPCAL_LINKA` through `LINKF`, `VGA25/VGA28/VGA41_PPLL_*`, and master/slave XDMA registers. A wrong instance prefix can still compile while programming the wrong hardware block.

Address-width and field-width assumptions are visible but not validated here. Many surface/address fields expose either full 32-bit low address masks or 8-bit high address masks, while geometry fields are frequently 14-bit. Consumers must enforce alignment and range limits before shifting values into these masks.

## Unresolved Cross-Chunk References

The complete include guard, license header, and early macro families are outside this chunk. This chunk only closes the guard.

The corresponding register offsets for every `<REGISTER>` name are outside this file or outside this line range. Without those offsets, this chunk describes bit layout but not MMIO addresses.

`HDMI_INFOFRAME_CONTROL0` is split across the previous chunk boundary. Lines 7459-7463 define audio and AVI mask fields that pair with the first visible shift in this chunk.

Some related display pipeline families began earlier in the file and are continued or complemented here. Examples include DCP CRC and DMIF address calculation masks seen earlier in the same header, while this chunk adds later color, scaler, timing, pipe, VGA, XDMA, and interrupt/status masks.

The semantic meaning of enumerated field values is not present. For fields such as gamma/regamma modes, CSC modes, pixel encodings, PLL source selectors, tiling modes, request modes, and power FSM status values, consumers need separate documentation or driver constants to map shifted numeric values to behavior.

Runtime sequencing for update locks, interrupt acknowledgment, coefficient/LUT RAM indexing, PLL programming, pipe power gating, and panel power sequencing is not described in this header and must be recovered from driver code or hardware programming guides in other chunks/files.
