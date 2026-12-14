..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)

==============================================================================
EVM OpenPGP Key Server client reference manual pages
==============================================================================


GNU Bash reference client manual
==================================

.. [1]  |evm-openpgp-key-receive|_

        Retrieves the OpenPGP keys uniquely
        associated to an external owner account (EOA)
        published on the Ethereum Virtual Machine (EVM)
        networks OpenPGP Key Server.

.. [2]  |evm-openpgp-publish|_

        Publishes Ethereum Virtual Machine (EVM) compatible
        networks' external owner accounts (EOAs) associated
        OpenPGP keys produced with EVM GNUPG on
        the EVM OpenPGP Key Server.


See also
============

.. [3]  |evm-gpg|_

        OpenPGP on Ethereum specification reference client,
        used by the 'pub' to sign the recipes.



.. [4]  |evmfs|_

        Ethereum Virtual Machine File System reference client,
        used by :command:`pub` to write recipes undeletably.


.. [5]  |evm-contract-call|_

        EVM Toolchain contract caller, used to interact
        with the Key server contracts.


.. [6]  `OpenPGP On Ethereum specification`_

        Set of rules the Key Server software is compliant
        with.


.. [7]  `EVM GNUPG documentation`_

        EVM GNU Privacy Guard HTML documentation.


.. [8]  `LibEVM library`_

        The programs in this manual are written using the library's
        functions.


.. [9]  `EVM OpenPGP Key Server Github git source code repository`_

        The Key Server source code git repository on
        The Martian Company's Github.


.. [10]  `Documentation authors`_

Bugs
=======

https://github.com/themartiancompany/evm-openpgp-keyserver/-/issues


Copyright
============

Copyright Pellegrino Prevete. AGPL-3.0.


.. include:: variables.rst
