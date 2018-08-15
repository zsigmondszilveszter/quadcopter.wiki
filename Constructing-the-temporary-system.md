Based on the [Linux From Scratch](http://www.linuxfromscratch.org/lfs/downloads/stable-systemd/LFS-BOOK-8.2-systemd.pdf) book.

The chapter 5 of the book talks about the building of a temporary system. This temporary system's role is to host and to incubate the further system building. In our case this temporary system is the base for our cross toolchain.

The automated script for building this temporary system is the docs/build_temporary_system.sh. 

    version_check.sh - checks the host system for needed packages and their versions.
    wget_list - list of needed LFS packages download location