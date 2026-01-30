#Read Menu
def fiturRead():
    sub_menu = 0
    while (True):
        print('''
        ----- Menampilkan Data Barang -----

        1. Tampilkan Daftar Barang yang Tersedia
        2. Cari Dengan ID Barang
        3. Kembali ke Menu Utama
        -----------------------------------------
    ''')
        sub_menu = int(input("Pilih Menu Tampilan Data: "))

        if sub_menu == 1:
            print("Daftar Barang:")
            for row in listBarang:
                print("ID : {}, Jenis Barang : {}, Nama Barang : {}, kategori : {}, stok : {}".format(row[0],row[1],row[2],row[3],row[4]))
        elif sub_menu == 2:
            id = input("Masukkan ID: ")
            exists = False
            data = []

            for row in listBarang:
                if row[0] == id:
                    exists = True
                    data = row

            if exists:
                print("Daftar Barang ID: {}".format(id))
                print("ID : {}, Jenis Barang : {}, Nama Barang : {}, kategori : {}, stok : {}".format(data[0],data[1],data[2],data[3],data[4]))
            else:
                print("-----Tidak Ada Data Barang-----")
        elif sub_menu == 3:
            break
        else:
            pass
        print()

#Create Menu
def fiturCreate ():
    sub_menu = 0
    while (True):
        print('''
            ----- Menambahkan Daftar Barang -----

            1. Tambah Daftar Barang
            2. Kembali ke Menu Utama
            ---------------------------------- 
        ''')
        sub_menu = int(input("Pilih Menu Menambahkan Data: "))
                   
        if sub_menu == 1:
            id = input("Masukkan ID Barang:")
            exists = False
            for row in listBarang:
                if row[0] == id:
                    exists = True

            if exists:
                    print("Data sudah tersedia")
            else:
                Jenis = input("Masukkan Jenis Barang :")
                Jenis = input("Masukkan Nama Barang:")
                kategoriBarang = input("Masukkan Kategori Barang :")
                jumlahstok = input("Masukkan Jumlah Stok :")
                    
                while(True):
                    pertanyaan = input('Apakah Data Barang Akan Disimpan? (ya/tidak) :')

                    if (pertanyaan == 'ya'):
                        row = [id, jenisBarang, namabarang, kategoriBarang, jumlahstok]
                        listBarang.append(row)
                        print('Data Barang Berhasil Ditambah')
                        break
                    if(pertanyaan == 'tidak'):
                        break
                    print()

        elif sub_menu == 2:
            break
        else:
            pass

    #Update Menu
def fiturUpdate ():
    sub_menu = 0
    while (True):
        print('''
            ----- Mengubah Data Barang -----

            1. Update Data Barang
            2. Kembali ke Menu Utama
        ''')
        sub_menu = int(input("Pilih Menu Update Data: "))
        if sub_menu == 1:
            id = input("Masukkan ID :")
            exists = False
            index = 0

            i = 0
            for row in jenisbarang:
                if row[0] == id:
                    exists = True
                    index = i
                    break
                i = i + 1

            if exists:
                data = jenisbarang[index]
                print("ID : {}, jenisbarang : {}, namabarang : {}, kategori : {}, stok : {}".format(data[0],data[1],data[2],data[3],data[4]))
                while(True):
                    pertanyaan = input("Ketik Y jika ingin update atau N Jika Ingin Cancel Update (Y/N) :")
                    if pertanyaan == "Y":
                        kolom = input("Masukkan Kolom yang Ingin di Edit\n(Jenis/Nama/Kategori/Stok):")

                        if kolom == "Jenis":
                            judulBaru = input("Masukkan Barang baru:")
                            while (True):
                                pertanyaan2 = input("Apakah Data Akan di Update (Y/N): ")
                                if pertanyaan2 == "Y":
                                    jenisbarang[index][1] = jenisbarang                                    print("Data Update")
                                    break
                                elif pertanyaan2 == "N":
                                    print("Data Tidak Terupdate")
                                    break
                                else:
                                    pass
                        if kolom == "namabarang":
                            penulisBaru = input("Masukkan Nama Barang baru:")
                            while (True):
                                pertanyaan2 = input("Apakah Data Akan di Update (Y/N): ")
                                if pertanyaan2 == "Y":
                                    jenisbarang[index][2] = namaBaru
                                    print("Data Update")
                                    break
                                elif pertanyaan2 == "N":
                                    print("Data Tidak Terupdate")
                                    break
                                else:
                                    pass
                        if kolom == "Kategori":
                            kategoriBaru = input("Masukkan Kategori Barang baru:")
                            while (True):
                                pertanyaan2 = input("Apakah Data Akan di Update (Y/N): ")
                                if pertanyaan2 == "Y":
                                    jenisbarang[index][3] = kategoriBaru
                                    print("Data Update")
                                    break
                                elif pertanyaan2 == "N":
                                    print("Data Tidak Terupdate")
                                    break
                                else:
                                    pass
                        elif kolom == "Stok":
                            stokBaru = input("Masukkan Stok Barang baru:")
                            while (True):
                                pertanyaan2 = input("Apakah Data Akan di Update (Y/N): ")
                                if pertanyaan2 == "Y":
                                    jenisbarang[index][4] = stokBaru
                                    print("Data Update")
                                    break
                                elif pertanyaan2 == "N":
                                    print("Data Tidak Terupdate")
                                    break
                                else:
                                    pass

                        break
                    if pertanyaan == "N":
                        print("Data Tidak Terhapus")
                        break
                print()
            else:
                print("Data Tidak Ada")
                print()
        elif sub_menu == 2:
            break
        else:
            pass

#Delete Menu
def fiturDelete ():
    sub_menu = 0
    while (True):
        print('''
            ----- Menghapus Data Barang -----

            1. Menghapus Data Barang
            2. Kembali ke Menu Utama
            --------------------------------
        ''')
        sub_menu = int(input("Pilih Menu Update Data: "))

        if sub_menu == 1:
            id = input("Masukkan Id :")
            exists = False
            index = 0

            i = 0
            for row in jenisbarang:
                if row[0] == id:
                    exists = True
                    index = i
                    break
                i = i + 1

            if exists:
                while(True):
                    pertanyaan = input("Apakah Data Akan di Hapus? (Y/N):")

                    if pertanyaan == "Y":
                        jenisbarang.pop(index)
                        print("Data Delete")
                        break
                    if pertanyaan == "N":
                        print("Data Tidak Terhapus")
                        break
                print()
            else:
                print("Data Tidak Ada")
                print()
        elif sub_menu == 2:
            break
        else:
            pass
main_menu = 0

def show_menu():
    print('''
            ----- stok peminjaman saranaprasarana -----

            1. Fitur Read 
            2. Fitur Create 
            3. Fitur Update 
            4. Fitur Delete 
            5. Exit Program
            -----------------------------------------
    ''')
while (True):
    show_menu()
    main_menu = int(input("Pilih Menu Utama: "))
    print()
    
    if main_menu ==  1:
        fiturRead()
    elif main_menu == 2:
        fiturCreate()
    elif main_menu == 3:
        fiturUpdate()
    elif main_menu == 4:
        fiturDelete()
    elif main_menu == 5:
        print('\nTerimakasih Sudah Berkunjung \nDitunggu Kedatangannya Kembali\n')
        break
    else:
        print("Menu yang anda pilih tidak tersedia. Silahkan coba lagi.")
    print()

