## `sources/mold/third-party/tbb/examples/graph/cholesky/cholesky.cpp`
- Purpose: benchmark and validate several Cholesky factorization implementations over a positive-definite matrix: plain MKL `dpotrf`, tiled Crout-style factorization, and two TBB flow-graph formulations (`join` and explicit dependency graph).
- Important symbols: global CLI/config state (`g_n`, `g_b`, `g_num_trials`, `g_alg_name`, `g_num_tbb_threads`, `g_benchmark_run`); `create_tile_array`/`collapse_tile_array` convert dense storage to `b x b` tiles; abstract `algorithm` wraps timing, optional validation, and output writing; `call_dpotf2`, `call_dtrsm`, `call_dsyr2k` are the tile kernels.
- Flow-graph specifics: `algorithm_join` uses `multifunction_node`, tag-matching `join_node`, and a compact `tag_t` union carrying `(k,j,i)` indices in bytes; `algorithm_depend` materializes the dependency DAG with `continue_node`s and `make_edge` calls matching the tiled Cholesky schedule.
- Dependencies/integration: relies on MKL BLAS/LAPACK (`dpotrf`, `dpotf2`, `dtrsm`, `dsyrk`, `dgemm`), TBB flow graph/timing/global control, and `matrix_init`/`matrix_write` from `init.cpp`; `main` parses CLI, constrains TBB parallelism, dispatches selected algorithm(s), and optionally emits factor/output files.
- Risks/study notes: `tag_t` only stores indices byte-wise, hence the enforced `n/b <= 256`; MKL `info` results are ignored everywhere, so factorization failures are not surfaced directly; validation tolerance is very loose (`10%` of element magnitude); `algorithm` mutates the copied result during validation by zeroing the upper triangle before recomputing `L*L^T`.

## `sources/mold/third-party/tbb/examples/graph/cholesky/init.cpp`
- Purpose: provide matrix input/output utilities for the Cholesky example, either reading a symmetric matrix from disk or generating a deterministic positive-definite one.
- Important symbols: `posdef_gen` builds a lower-triangular `L`, transposes it to `LT`, then computes `A = L * LT` with `cblas_dgemm`; `matrix_init` reads `n` and lower-triangular entries or allocates/generated data; `matrix_write` writes either full or triangular-friendly output.
- Dependencies/integration: uses CBLAS (`mkl_cblas.h`) and is the implementation backing the forward declarations in `cholesky.cpp`.
- Risks/study notes: file-read and file-write failures terminate with `std::exit`; input format is assumed to contain only lower-triangular values and is mirrored to keep symmetry; output format for `is_triangular=true` writes two matrix views separated by a blank line, which matters for any downstream parser.

## `sources/mold/third-party/tbb/examples/graph/dining_philosophers/CMakeLists.txt`
- Purpose: build and register execution targets for the `dining_philosophers` TBB graph example.
- Important configuration: includes shared `../../common/cmake/common.cmake`, applies `set_common_project_settings(tbb)`, links `TBB::tbb` and `Threads::Threads`, and applies `${TBB_CXX_STD_FLAG}`.
- Integration role: defines `run_dining_philosophers` with `auto 5` and a lighter test target with `auto 3`, so the example is wired into the examples/test harness rather than being a standalone ad hoc build.
- Study notes: no custom compile definitions or platform branches here; behavior is mostly inherited from the shared common CMake module.

## `sources/mold/third-party/tbb/examples/graph/dining_philosophers/dining_philosophers.cpp`
- Purpose: model dining philosophers as a TBB flow graph where each philosopher cycles through think, acquire two chopsticks, eat, release chopsticks, and optionally repeat.
- Important symbols: `RunOptions`/`ParseCommandLine`; `chopstick`; `join_node_type` is a reserving join over `(thinking_done, left chopstick, right chopstick)`; `philosopher` tracks `my_count`; `think_node_body`, `eat_node_body`, `forward_node_body` adapt member functions into graph nodes.
- Graph structure: per philosopher, a `function_node` for thinking feeds a `queue_node<continue_msg>`, which joins with two `queue_node<chopstick>` inputs, then an eat node, then a `multifunction_node` that re-enqueues chopsticks and possibly restarts thinking.
- Dependencies/integration: uses TBB flow graph, `spin_mutex` for serialized verbose output, `global_control` to sweep thread counts from the shared utility parser, and `utility::report_elapsed_time` for benchmark-style output.
- Risks/study notes: correctness depends on the reserving join preventing double-consumption of chopsticks; runtime is intentionally long (`10` think/eat cycles of one second each); nodes are heap-allocated and manually deleted; `join_output` payload contents are ignored in `eat()`, so resource ownership is expressed structurally by graph edges rather than object state.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/CMakeLists.txt`
- Purpose: build the `fgbzip2` example, which combines a bundled bzip2 implementation with TBB graph-based orchestration.
- Important configuration: executable includes compression/decompression/library sources plus the graph driver; links `TBB::tbb` and `Threads::Threads`; applies `${TBB_CXX_STD_FLAG}`.
- Platform details: MSVC + IntelLLVM adds CRT deprecation defines; MSVC + Intel/IntelLLVM forces `/FORCE:MULTIPLE /INCREMENTAL:NO`, likely to tolerate duplicate symbols or linker behavior in this imported codebase.
- Integration role: registers normal and perf run targets using `-b=9 -async` and the executable path as input.
- Risks/study notes: the example mixes a third-party codec codebase with local graph glue, so linker flags and symbol hygiene are part of the build story.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/blocksort.cpp`
- Purpose: implement bzip2’s block-sorting stage, including fallback suffix sorting for repetitive data and the main Burrows-Wheeler transform sort for normal blocks.
- Important symbols: fallback path (`fallbackSimpleSort`, `fallbackQSort3`, `fallbackSort`); main path (`mainGtU`, `mainSimpleSort`, `mainQSort3`, `mainSort`); public entrypoint `BZ2_blockSort(EState*)`.
- Dependencies/integration: operates on `EState` buffers and constants from `bzlib_private.hpp`; called from `BZ2_compressBlock` in `compress.cpp`; uses assertion/logging macros and shared CRC/randomization-related constants.
- Integration role: fills `ptr`/`arr1` with sorted suffix order and computes `origPtr`, which downstream compression uses to emit the BWT primary index.
- Risks/study notes: heavily macro-ized legacy code, so control flow is dense and easy to misread; many internal sanity checks rely on `AssertH`; fallback selection is budget/work-factor driven, not automatic by content alone; memory aliasing assumptions are important because `arr1`, `arr2`, `block`, `ptr`, and `quadrant` overlap.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib.cpp`
- Purpose: provide the public bzip2-like API implementation for stream compression/decompression, stdio wrappers, buffer-to-buffer helpers, and version/error utilities.
- Important symbols: allocator hooks (`default_bzalloc`, `default_bzfree`), stream lifecycle (`BZ2_bzCompressInit/End`, `BZ2_bzDecompressInit/End`), compressor state machine (`handle_compress`, `BZ2_bzCompress`), output expansion routines (`unRLE_obuf_to_output_FAST`, `..._SMALL`), stdio wrapper struct `bzFile`.
- Dependencies/integration: owns `EState`/`DState` allocation defined in `bzlib_private.hpp`; delegates block compression to `BZ2_compressBlock` and parsing to `BZ2_decompress`; exports the API declared in `bzlib.hpp`.
- Integration role: this is the codec library layer consumed by `fgbzip2.cpp` through `BZ2_bzBuffToBuffCompress`, and it also exposes standalone file/stream APIs equivalent to libbzip2.
- Risks/study notes: many functions return error codes but some internal helpers abort or `exit`; stream state transitions are strict (`BZ_SEQUENCE_ERROR` on misuse); arithmetic like `items * size` in `default_bzalloc` is unchecked; buffer-to-buffer compression trusts caller-provided output sizing.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib.hpp`
- Purpose: public C ABI for the bundled bzip2-compatible library.
- Important symbols: action/status constants (`BZ_RUN`, `BZ_FINISH`, `BZ_OK`, `BZ_DATA_ERROR`, etc.), `bz_stream`, `BZFILE`, and all exported low-level, stdio, and convenience functions.
- ABI/configuration: `extern "C"` guards, Windows-specific `BZ_API`/`BZ_EXTERN` decoration logic, optional `BZ_NO_STDIO`, and `BZ_MAX_UNUSED` for stdio buffering.
- Integration role: consumed directly by `fgbzip2.cpp`; all implementation files must conform to the types and calling conventions declared here.
- Risks/study notes: this is an ABI boundary, so layout of `bz_stream` and numeric error codes matter; header preserves legacy naming and stdio optionality rather than modern C++ wrappers.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib_private.hpp`
- Purpose: internal header for the bundled bzip2 implementation, defining private types, constants, macros, stream state structures, and internal function declarations.
- Important symbols: primitive typedefs (`Int32`, `UInt32`, `UChar`), assertion/logging macros, allocation macros `BZALLOC`/`BZFREE`, codec constants (`BZ_MAX_ALPHA_SIZE`, `BZ_N_GROUPS`, `BZ_N_OVERSHOOT`), compression state `EState`, decompression state `DState`, and bitstream/BWT helper macros.
- Dependencies/integration: included by all codec source files; bridges public API types from `bzlib.hpp` to internal implementation details like MTF tables, CRC, randomization tables, and decode tables.
- Integration role: central contract for the internal codec implementation; almost every other `fgbzip2` source file depends on its layout and macros.
- Risks/study notes: many macros capture a local `strm`/`s` variable name convention, so refactoring is brittle; `nullptr` compatibility hack under `BZ_NO_STDIO` shows this is portability-oriented legacy code rather than type-safe modern C++; struct layouts are large and mutation-heavy.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/compress.cpp`
- Purpose: implement the non-sorting half of bzip2 compression: bitstream writing, move-to-front transform generation, Huffman table optimization, and full block emission.
- Important symbols: bitstream helpers `BZ2_bsInitWrite`, `bsW`, `bsPutUInt32`, `bsPutUChar`; transform stages `makeMaps_e`, `generateMTFValues`, `sendMTFValues`; block writer `BZ2_compressBlock`.
- Dependencies/integration: consumes sorted block state from `BZ2_blockSort`, uses Huffman helpers from `huffman.cpp`, and writes into `EState::zbits`/`numZ` defined in `bzlib_private.hpp`.
- Integration role: called by `bzlib.cpp` after input has been packed into a block; emits stream header, per-block headers, Huffman-coded payload, and trailer CRC.
- Risks/study notes: optimized fast paths are specialized for common cases (`nGroups == 6`, group size `50`) and rely on manual macro unrolling; storage aliasing is explicit and important (`arr1` reused as `ptr` and then `mtfv`, `arr2` reused for block and output bit buffer); block randomization is always emitted as disabled, but decode support remains.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/crctable.cpp`
- Purpose: define the static CRC lookup table used by the codec’s `BZ_UPDATE_CRC` macro.
- Important symbols: global `UInt32 BZ2_crc32Table[256]`.
- Dependencies/integration: referenced from compression and decompression paths through macros in `bzlib_private.hpp`.
- Study notes: this is pure data, but it is ABI-relevant in the sense that CRC behavior must match the codec format exactly.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/decompress.cpp`
- Purpose: implement the bzip2 decompression state machine, including header parsing, Huffman/MTF decoding, inverse BWT setup, and transition into run-length output.
- Important symbols: `makeMaps_d`, state-machine macros `RETURN`, `GET_BITS`, `GET_MTF_VAL`, and main entrypoint `BZ2_decompress(DState*)`.
- Dependencies/integration: uses `DState` from `bzlib_private.hpp`, Huffman decode table builder from `huffman.cpp`, and hands completed block state to the output-expansion helpers in `bzlib.cpp`.
- Integration role: counterpart to `compress.cpp`; parses stream metadata, reconstructs `tt` or `ll16`/`ll4` depending on `smallDecompress`, validates bounds, and sets up `s->state = BZ_X_OUTPUT`.
- Risks/study notes: heavily stateful and resumable, with many locals mirrored into `save_*` fields to support incremental input; extensive bounds checks reject malformed data, but readability is low because parser control flow is macro-driven; two storage modes (`FAST` vs `SMALL`) materially change memory layout and output reconstruction.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/fgbzip2.cpp`
- Purpose: demonstrate graph-based file compression by chunking an input file, compressing chunks with `BZ2_bzBuffToBuffCompress`, and writing them in order, with both synchronous and `async_node`-based I/O variants.
- Important symbols: `Buffer`, `BufferMsg`, `BufferCompressor`, `IOOperations`; async orchestration via `AsyncNodeActivity`, `async_file_reader_node`, `async_file_writer_node`; top-level flows `fgCompressionAsyncNode` and `fgCompression`.
- Dependencies/integration: depends on `bzlib.hpp` for chunk compression, TBB flow graph/concurrent queue/timing, and shared CLI utility parsing.
- Integration role: this is the actual example executable built by the CMake target; it exercises the bundled codec in a flow-graph pipeline rather than exposing a reusable library API.
- Risks/study notes: compressed chunks are concatenated independently, so the output is a sequence of bzip2 streams/chunks rather than a single shared-stream compression context; `BufferCompressor` ignores the return code from `BZ2_bzBuffToBuffCompress`; the async variant leaks buffers because `writingLoop` never calls `BufferMsg::destroyBufferMsg`, unlike the synchronous writer; `AsyncNodeActivity` destructor unconditionally joins `m_fileReaderThread`, which is only safe if `submitRead` always ran.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/huffman.cpp`
- Purpose: implement low-level Huffman code length construction, canonical code assignment, and decode-table generation used by the codec.
- Important symbols: heap-management macros `UPHEAP`/`DOWNHEAP`, `BZ2_hbMakeCodeLengths`, `BZ2_hbAssignCodes`, `BZ2_hbCreateDecodeTables`.
- Dependencies/integration: used by `compress.cpp` to build codebooks and by `decompress.cpp` to rebuild decoding tables from transmitted lengths.
- Integration role: encapsulates the Huffman-specific math so the higher-level compressor/decompressor can work in terms of symbol frequencies and code lengths.
- Risks/study notes: code length limiting is iterative and can rescale weights repeatedly if `maxLen` is exceeded; macros and manual heap arrays reflect performance-oriented C heritage rather than safer abstractions.

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/randtable.cpp`
- Purpose: define the static randomization table used for legacy bzip2 block randomization support.
- Important symbols: global `Int32 BZ2_rNums[512]`.
- Dependencies/integration: referenced through `BZ_RAND_*` macros in `bzlib_private.hpp`; decode paths still use it when reading randomized legacy blocks.
- Study notes: compressor side in this subset no longer emits randomized blocks, so this table primarily preserves backward-compatible decompression behavior.

## `sources/mold/third-party/tbb/examples/graph/logic_sim/CMakeLists.txt`
- Purpose: build and register the `logic_sim` example.
- Important configuration: shared common CMake inclusion, TBB project settings, executable `logic_sim` from `test_all.cpp`, and linkage to `TBB::tbb` plus `Threads::Threads`.
- Integration role: defines regular and perf execution targets (`4` and `auto silent`), wiring the example into the shared examples harness.
- Study notes: only the build/test entry points are visible here; logic behavior lives elsewhere.

## `sources/mold/third-party/tbb/examples/graph/logic_sim/D_latch.hpp`
- Purpose: define a composite TBB flow-graph node modeling a D latch from primitive logic-gate nodes.
- Important symbols: `D_latch` derives from `oneapi::tbb::flow::composite_node<std::tuple<signal_t, signal_t>, std::tuple<signal_t, signal_t>>`; internal nodes are two broadcast input ports (`D_port`, `E_port`), `not_gate`, two `and_gate<2>`, and two cross-coupled `nor_gate<2>`.
- Dependencies/integration: depends on `basics.hpp` for `signal_t` and gate node types; uses `make_edge`, `input_port`, and `output_port` to expose the latch as a reusable subgraph.
- Integration role: packages the latch wiring into a composable graph component with two inputs (`D`, enable) and two outputs (the complementary NOR outputs), suitable for larger logic simulations.
- Risks/study notes: correctness relies on the semantics of the gate nodes in `basics.hpp`, which are not shown here; `my_graph` is stored but unused beyond initialization; as a header-only composite definition, graph topology is encoded entirely in constructor wiring.
