# Research: sources/cmake/Tests/FindProtobuf/Test/CMakeLists.txt

## Purpose
This file locates Protobuf and wires the result into the test build; defines build targets such as test_tgt, test_var, test_tgt_lite, test_var_lite.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_executable, target_link_libraries, add_test, target_include_directories, target_compile_features, set.
- Imported targets or namespaces referenced: protobuf::libprotobuf, protobuf::libprotobuf-lite, protobuf::libprotoc, protobuf::protoc.
- Key CMake variables: Protobuf_INCLUDE_DIRS, Protobuf_LIBRARIES, Protobuf_LITE_LIBRARIES, Protobuf_PROTOC_LIBRARIES, PROTO_SRC, PROTO_HEADER, CMAKE_CURRENT_BINARY_DIR, DESC_PROTO_SRC, DESC_PROTO_DESC, gRPC_CPP_PLUGIN, Protobuf_PROTOC_EXECUTABLE.
- Source/config inputs mentioned directly: main.cxx, main-protoc.cxx, main-generate.cxx, main-desc.cxx, main-generate-grpc.cxx.

## Control Flow
- Starts by declaring the `TestFindProtobuf CXX` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for Protobuf before consumers are declared.
- Creates targets in sequence: test_tgt, test_var, test_tgt_lite, test_var_lite, test_tgt_protoc, test_var_protoc.
- Registers test entry points: test_tgt, test_var, test_tgt_lite, test_var_lite, test_tgt_protoc, test_var_protoc.

## Dependencies
- External package discovery depends on: Protobuf.
- Linked/imported targets include: protobuf::libprotobuf, protobuf::libprotobuf-lite, protobuf::libprotoc, protobuf::protoc.
- Local file dependencies referenced from this script: main.cxx, main-protoc.cxx, main-generate.cxx, main-desc.cxx, main-generate-grpc.cxx.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `test_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindProtobuf CXX`.
- Test registrations present: test_tgt, test_var, test_tgt_lite, test_var_lite, test_tgt_protoc, test_var_protoc, test_tgt_protoc_version, test_generate.
- Build targets declared: test_tgt, test_var, test_tgt_lite, test_var_lite, test_tgt_protoc, test_var_protoc, msgs, test_generate.
- Positive configuration requires `find_package` to resolve Protobuf.
